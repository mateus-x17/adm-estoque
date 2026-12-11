# 07 — Perguntas Difíceis de Entrevista e Simulação Interativa

> **Objetivo desta etapa:** Preparar você para um entrevistador técnico exigente (nível Pleno/Sênior), que vai desafiar suas escolhas, investigar edge cases do seu código e testar se você domina de verdade os fundamentos por trás do **Estoque.OS**.

---

## Parte 1 — Banco de 18 Perguntas Difíceis (Com Gabarito Estratégico)

---

### Pergunta 1 — *"Por que você não utilizou Redis nesse projeto?"*

1. **O que o entrevistador está avaliando:** Se você escolhe ferramentas por modinha ou por análise real de custo, latência e arquitetura.
2. **Resposta técnica recomendada:**
   > "Porque hoje o backend roda em instância única no Render. Nesse cenário, um `Map` em memória com TTL (`60s` no `userCache`, `30s` no `namesCache`, `10 min` na idempotência), limpeza periódica (`.unref()`) e invalidação ativa em toda escrita de usuário ou loja resolve o gargalo real — cortar ~140 ms de latência WAN até o Neon por requisição autenticada — sem pagar custo adicional nem adicionar outro salto de rede WAN por request. Eu sei exatamente onde essa abordagem deixa de funcionar: assim que precisarmos escalar horizontalmente para 2+ instâncias atrás de um Load Balancer, Redis vira obrigatório para centralizar cache de sessão com invalidação compartilhada, chaves de idempotência (`SET NX EX`) e store do rate limiter."
3. **O que evitar responder:** *"Não deu tempo"*, *"Não sei usar Redis"* ou *"Cache em memória sempre substitui Redis"*.
4. **Possível pergunta de aprofundamento:** *"Se você plugar Redis depois e o Redis cair em produção, sua API para de autenticar?"* *(Resposta: não deveria — o padrão seguro é operar o cache em modo **fail-open** com timeout curto: se o Redis falhar ou demorar, o `authMiddleware` faz fallback direto para o PostgreSQL, perdendo velocidade sem perder disponibilidade nem segurança.)*

---

### Pergunta 2 — *"Por que você não implementou isso com Fastify? Qual seria o problema de utilizar apenas Express?"*

1. **O que o entrevistador está avaliando:** Conhecimento real de diferenças técnicas entre Express e Fastify e capacidade de localizar o gargalo real de uma API.
2. **Resposta técnica recomendada:**
   > "Eu escolhi Express 5 pela rapidez de integração com middlewares maduros (`helmet`, `cors`, `express-rate-limit`, `multer`) e porque o Express 5 já resolve o maior ponto fraco do Express 4, capturando Promises rejeitadas em handlers `async` automaticamente. A diferença prática para o Fastify é que o Fastify oferece maior throughput de roteamento, serialização acelerada com `fast-json-stringify` via JSON Schema e Pino integrado de fábrica. Só que no Estoque.OS, o tempo de CPU no Express (~sub-milissegundo) nunca foi o gargalo — o gargalo real eram os ~140 ms de latência de rede até o Neon e queries N+1 nos relatórios. Resolver SQL, índices e cache trouxe muito mais retorno. Num serviço de altíssimo RPS com serialização JSON intensa, Fastify seria minha escolha."
3. **O que evitar responder:** *"Express é mais fácil"* ou *"Express e Fastify têm a mesma performance em qualquer cenário"*.
4. **Possível pergunta de aprofundamento:** *"Sem JSON Schema compilado do Fastify, como você garante hoje que payloads inválidos não quebrem sua API?"* *(Resposta honesta: hoje uso `validationMiddleware.js` + validações e mapeamento explícito de campos nos services + `errorHandler` tratando `entity.parse.failed` e erros do Prisma; em uma evolução com time maior, adotaria Zod com `.strict()` na borda.)*

---

### Pergunta 3 — *"Por que você construiu um monólito em vez de microsserviços?"*

1. **O que o entrevistador está avaliando:** Maturidade arquitetural para evitar *over-engineering* e entender o custo real de consistência distribuída.
2. **Resposta técnica recomendada:**
   > "Porque o domínio do Estoque.OS tem forte acoplamento transacional: criar um pedido multi-item precisa validar `Loja` e `Fornecedor`, travar `Produto` com `FOR UPDATE`, inserir `Pedido` e `ItemPedido`, atualizar saldo e gravar o livro-razão `Movimento` na mesma transação ACID. Quebrar isso em microsserviços sem ter múltiplos times independentes ou gargalos isolados trocaria transações ACID simples por Sagas, Outbox Pattern, consistência eventual, latência de rede e muito custo operacional. Optei por um **monólito modular** bem organizado por domínio (`auth`, `stores`, `users`, `products`, `categories`, `suppliers`, `orders`, `movements`), deixando a porta aberta para extrair no futuro apenas o que realmente precisar de escala ou ciclo independente — como emissão fiscal ou processamento pesado de planilhas."
3. **O que evitar responder:** *"Microsserviços são complicados demais"* ou *"Microsserviços são sempre piores"*.
4. **Possível pergunta de aprofundamento:** *"Se a empresa crescesse e você tivesse que extrair um módulo primeiro para um serviço separado, qual seria e por quê?"* *(Resposta: um futuro módulo fiscal de NFC-e/SEFAZ ou um worker de importação/relatórios massivos, por terem perfil assíncrono, dependência externa instável e consumo de CPU/memória bem diferente do PDV síncrono.)*

---

### Pergunta 4 — *"Como você impede que dois vendedores vendam a última unidade do mesmo produto ao mesmo tempo — e como evita deadlock em pedidos com vários itens?"*

1. **O que o entrevistador está avaliando:** Domínio sólido de concorrência em banco de dados relacional (*lost update*, lock pessimista, *lock ordering*).
2. **Resposta técnica recomendada:**
   > "Dentro de `orderService.createOrder`, eu abro uma `prisma.$transaction` e executo um lock pessimista em lote via SQL nativo: `SELECT ... FROM "Produto" WHERE id = ANY(...) AND "organizacaoId" = ... AND "lojaId" = ... ORDER BY id ASC FOR UPDATE`. A validação de produto ativo e saldo suficiente acontece **somente depois** do lock adquirido. Então, se duas vendas disputam a última unidade, a segunda espera o commit da primeira e já lê saldo zero, recebendo `400 Estoque insuficiente`.
   >
   > Para evitar deadlock circular em carrinhos multi-item — onde a Transação A trava Produto 1 e espera Produto 2 enquanto a B trava Produto 2 e espera Produto 1 — eu primeiro agrupo itens duplicados do carrinho em um `Map` e ordeno os IDs em ordem crescente (`sort` + `ORDER BY id ASC`). Como todas as transações travam recursos sempre na mesma ordem determinística, o ciclo de espera nunca se forma. O mesmo vale no estorno (`cancelOrder`), e no ajuste unitário (`productService.js`) ainda uso `FOR UPDATE OF p` para não travar a linha da tabela `Loja` no `JOIN`."
3. **O que evitar responder:** *"O Prisma `$transaction` já impede concorrência sozinho"* (falso — no isolamento padrão `READ COMMITTED` do PostgreSQL, duas transações sem `FOR UPDATE` podem ler o mesmo saldo simultaneamente!).
4. **Possível pergunta de aprofundamento:** *"Por que você usou `SELECT ... FOR UPDATE` em vez de `SERIALIZABLE` isolation level ou update condicional `WHERE quantidade >= qtd`?"* *(Resposta: `SERIALIZABLE` gera erros de serialização que exigem loop de retry em toda a transação; `FOR UPDATE` ordenado serializa cirurgicamente apenas os produtos daquele pedido. Já o update condicional atômico `UPDATE ... SET quantidade = quantidade - qtd WHERE quantidade >= qtd` seria uma alternativa excelente para reduzir ainda mais o tempo de lock em altíssima contenção de um único SKU.)*

---

### Pergunta 5 — *"Como você garante que uma operação (venda ou ajuste) não seja processada duas vezes?"*

1. **O que o entrevistador está avaliando:** Entendimento real de idempotência, falhas de rede e diferenças entre estado em memória vs. persistido.
2. **Resposta técnica recomendada:**
   > "Em `POST /orders` e `POST /products/:id/adjust`, aceito `Idempotency-Key` isolada por tenant (`orgId:lojaId:key`, TTL de 10 minutos). Ao iniciar, marco a chave como `PROCESSING`; uma requisição concorrente com a mesma chave recebe `409 Conflict`. Ao concluir, salvo `status: DONE` junto com o resultado e devolvo exatamente o mesmo pedido em qualquer retentativa sem reexecutar a baixa de estoque. Se ocorrer erro na transação, apago a chave no `catch` para permitir nova tentativa válida. No ajuste unitário, quando não há chave explícita, ainda existe um debounce de `1200 ms` retornando `429`.
   >
   > Com total transparência: hoje esse controle fica em `Map` na memória do processo, o que atende instância única. Em ambiente multi-instância ou com garantia contra queda exatamente após o commit do banco, eu moveria a chave para uma tabela `idempotency_keys` com `UNIQUE` gravada **dentro da mesma transação** no PostgreSQL (ou Redis `SET NX EX` para coordenação distribuída)."
3. **O que evitar responder:** *"Eu desabilito o botão no React quando o usuário clica"* (isso é UX, não proteção de backend).
4. **Possível pergunta de aprofundamento:** *"E se um pedido for criado no PostgreSQL e o servidor cair 1 milissegundo antes de enviar a resposta HTTP 201 ao cliente?"* *(Resposta: com o mapa em memória, o processo reinicia sem a chave e um retry duplicaria o pedido; persistindo a `Idempotency-Key` na própria transação SQL do PostgreSQL, o retry encontra a chave já commitada e devolve o pedido original com segurança.)*

---

### Pergunta 6 — *"Como você garante que uma mensagem/tarefa assíncrona não seja processada duas vezes — caso adote filas no futuro?"*

1. **O que o entrevistador está avaliando:** Conhecimento de sistemas distribuídos mesmo em recursos ainda não implementados no projeto.
2. **Resposta técnica recomendada:**
   > "Hoje o Estoque.OS ainda não usa fila externa — todas as operações de negócio rodam síncronas no ciclo HTTP. Mas se introduzirmos RabbitMQ ou BullMQ no futuro (por exemplo, para emissão de NFC-e ou importação de 50 mil linhas), o princípio fundamental é assumir entrega **at-least-once**, porque o worker sempre pode processar e cair antes de enviar o `ACK`. Para garantir que o efeito não duplique, eu colocaria um `eventId` único na mensagem e tornaria o consumidor idempotente gravando esse `eventId` numa tabela de eventos processados com constraint `UNIQUE` (na mesma transação do efeito no banco), além de usar *retry* com backoff exponencial + jitter e **Dead Letter Queue (DLQ)** para *poison pills*."
3. **O que evitar responder:** Falar como se já existisse RabbitMQ/Kafka rodando no Estoque.OS, ou dizer que filas garantem entrega *exactly-once* automaticamente.
4. **Possível pergunta de aprofundamento:** *"E como evitar perder a mensagem se o banco commitar e o processo morrer antes de publicar na fila?"* *(Resposta: **Transactional Outbox Pattern** — grava o evento numa tabela `outbox` dentro da mesma transação do PostgreSQL e um relay/CDC publica na fila com Publisher Confirms.)*

---

### Pergunta 7 — *"O que aconteceria se o PostgreSQL (Neon) ficasse indisponível?"*

1. **O que o entrevistador está avaliando:** Análise de modos de falha, tratamento seguro de exceções e honestidade sobre limites de resiliência.
2. **Resposta técnica recomendada:**
   > "Como o PostgreSQL é a fonte única de verdade transacional, operações de escrita e leituras de negócio ficariam indisponíveis enquanto o banco estiver fora. O que o código já protege nesse cenário: (1) o `errorHandler.js` captura a falha como erro `500` não-operacional, grava o stack completo no Pino com `X-Request-Id` e retorna uma mensagem genérica segura sem vazar SQL ou credenciais; (2) o healthcheck `GET /test-db` detecta a indisponibilidade imediatamente e suprime `details` em produção; e (3) usuários em cache hit no `userCache` passam pelo `authMiddleware`, mas falham de forma controlada na camada de service. O que eu adicionaria para alta disponibilidade comercial: retry com backoff curto para quedas transitórias de conexão, Circuit Breaker para falhar rápido sem acumular sockets e banco gerenciado com failover automático / Read Replica."
3. **O que evitar responder:** *"O cache segura o sistema funcionando"* (falso — só o contexto de sessão fica em cache por 60s).
4. **Possível pergunta de aprofundamento:** *"Por que você usa o endpoint `-pooler` (PgBouncer) do Neon em vez da conexão direta?"* *(Resposta: para multiplexar conexões de clientes sobre um pool gerenciado, evitando exaustão de `max_connections` do PostgreSQL e reduzindo o custo de handshake TLS/TCP em ambiente cloud/serverless.)*

---

### Pergunta 8 — *"Como seu sistema se comportaria com 10 mil requisições simultâneas?"*

1. **O que o entrevistador está avaliando:** Realismo de engenharia (nunca inventar benchmarks!) e habilidade de diagnosticar gargalos em ordem de quebra.
2. **Resposta técnica recomendada:**
   > "Sendo totalmente honesto: eu não executei teste de carga nessa escala, e com a infraestrutura atual (instância única no Render + Neon tier padrão + rate limiter de `400 req/15min/IP`) o sistema **não suportaria** 10 mil requisições simultâneas.
   >
   > Os gargalos que estourariam primeiro seriam:
   > 1. **Rate limit e instância única:** o `apiLimiter` barraria tráfego concentrado por IP e um único processo Node saturaria conexões/CPU (especialmente se chegarem chamadas com `limit=all`, `bcryptjs` ou `ExcelJS`).
   > 2. **PostgreSQL e contenção de locks:** o pool de conexões saturaria, e os loops `for ... await` dentro de `createOrder` segurariam travas `FOR UPDATE` tempo demais sob alta disputa dos mesmos SKUs.
   > 3. **Uploads síncronos:** arquivos passando pelo disco local até o Cloudinary esgotariam I/O e sockets.
   >
   > Para suportar 10k req/s de verdade: réplicas horizontais atrás de Load Balancer, Redis para cache/idempotência/rate-limit distribuído, remoção de `limit=all`, batching em `createOrder`, Read Replicas para dashboards/relatórios, *direct-to-Cloudinary* no frontend e testes de carga progressivos com `k6`."
3. **O que evitar responder:** *"Como Node.js é assíncrono, aguenta 10 mil requisições fácil."* (Sinal imediato de falta de experiência em produção.)
4. **Possível pergunta de aprofundamento:** *"E se 1.000 dessas requisições forem tentando vender o mesmo produto promocional ao mesmo tempo?"* *(Resposta: `FOR UPDATE` serializaria todas na mesma linha virando gargalo; para flash sales, faria sentido usar `UPDATE ... SET quantidade = quantidade - $1 WHERE id = $2 AND quantidade >= $1` com transação mínima, ou reserva em Redis com liquidação assíncrona via fila.)*

---

### Pergunta 9 — *"Qual é o maior gargalo da sua arquitetura atualmente?"*

1. **O que o entrevistador está avaliando:** Capacidade de enxergar o próprio código com olhar clínico e priorizar o que realmente importa.
2. **Resposta técnica recomendada:**
   > "Eu destacaria três gargalos concretos em camadas diferentes:
   > - **Na percepção imediata do usuário (Frontend):** o `delay(1000)` fixo no `apiClient.js` antes de cada `fetch`, que adiciona 1 segundo em todas as telas — fácil de corrigir trocando por um timer só para exibir o toast se a resposta passar de 1s.
   > - **Em Banco/API:** a existência residual de `limit=all` nas listagens (que precisa migrar para um endpoint SQL agregado `flow-summary`) e os loops sequenciais `for ... await` dentro da transação de `createOrder`.
   > - **Em Escala Horizontal:** o fato de `userCache`, idempotência e rate limit estarem em memória local, travando o backend em instância única até a migração para Redis."
3. **O que evitar responder:** *"Não existe gargalo, já otimizei tudo"* ou apontar algo irrelevante.
4. **Possível pergunta de aprofundamento:** *"Com apenas 3 dias para melhorar performance antes de entrar um cliente grande, o que você faria primeiro?"* *(Resposta: Dia 1 — remover `delay(1000)` no `apiClient.js` e fazer `React.lazy` no Vite; Dia 2 — criar `GET /movements/flow-summary` removendo `limit=all` e trocar loops de `createOrder` por `createMany`; Dia 3 — rodar benchmark HTTP medindo p50/p95/p99.)*

---

### Pergunta 10 — *"Como o Event Loop do Node.js é afetado pelas operações do Estoque.OS?"*

1. **O que o entrevistador está avaliando:** Domínio interno do runtime Node.js (JS thread única vs. `libuv` thread pool, CPU-bound vs. I/O-bound).
2. **Resposta técnica recomendada:**
   > "A maioria das rotas é puramente I/O-bound (queries no Neon, uploads HTTPS ao Cloudinary), então o Event Loop não bloqueia. Mas eu tenho total clareza sobre os **dois pontos CPU-bound reais** no código:
   > 1. **`bcryptjs` (custo 10):** diferente do `bcrypt` nativo em C++ que roda no thread pool da `libuv`, o `bcryptjs` é JS puro (dividido em ticks assíncronos na thread principal). Mitiguei o risco mantendo custo 10 e colocando `loginLimiter` (`25/15min`) e `registerLimiter` (`15/1h`), e sob alto volume de logins trocaria para `bcrypt` nativo ou `argon2`.
   > 2. **`ExcelJS` na importação/exportação:** parsing de XML/ZIP de `.xlsx` consome CPU e heap; por isso travei o limite em `2 MB` e `5.000` linhas (`MAX_IMPORT_ROWS`). Se precisássemos importar 100 mil linhas, tiraria da thread principal usando `worker_threads` ou uma fila com worker separado."
3. **O que evitar responder:** *"Tudo no Node é assíncrono, então `bcryptjs` e `ExcelJS` não afetam o Event Loop."*
4. **Possível pergunta de aprofundamento:** *"Para que serve o `.unref()` que você colocou nos `setInterval` e no timeout do Graceful Shutdown?"* *(Resposta: no Node.js, timers ativos mantêm o Event Loop vivo impedindo o processo de encerrar; chamar `.unref()` informa ao runtime que aquele timer de limpeza/contingência não deve segurar o processo aberto quando o servidor HTTP já fechou.)*

---

### Pergunta 11 — *"Se o `userCache` dura 60 segundos, um colaborador demitido ou suspenso continua acessando o sistema por 1 minuto?"*

1. **O que o entrevistador está avaliando:** Atenção a consistência de cache em fluxos de segurança (*stale cache*).
2. **Resposta técnica recomendada:**
   > "Não — eu tratei exatamente esse risco. Embora o `userCache` no `authMiddleware.js` tenha TTL de 60 segundos para economizar ~140 ms de ida ao Neon no caminho feliz, toda operação crítica de RH e filial — suspender (`SUSPENSO`), colocar em `FERIAS`, transferir loja, editar usuário, demitir (`DELETE /users/:id`) ou inativar uma loja (`PATCH /stores/:id/status`) — chama **`invalidateUserCache(...)`** imediatamente após a escrita. Na requisição seguinte, o token cai em cache miss, consulta o banco e recebe `403` ou `401` na hora. A única condição em que isso exigiria ajuste é em múltiplas instâncias, quando a invalidação precisaria acontecer no Redis compartilhado."
3. **O que evitar responder:** *"Ele só fica bloqueado quando o JWT de 8 horas expirar"* (errado — o seu código já resolve isso muito melhor!).
4. **Possível pergunta de aprofundamento:** *"E se um usuário alterar a própria senha em um dispositivo enquanto outra sessão está logada com o JWT válido?"* *(Resposta honesta: hoje o JWT não guarda `tokenVersion`/`passwordChangedAt`, então outro dispositivo com token válido ainda autenticaria até expirar as 8h; adicionar `tokenVersion` no `Usuario` e no payload do JWT fecharia esse cenário completamente.)*

---

### Pergunta 12 — *"Como você garante que um `GERENTE` malicioso não altere o header `X-Loja-Id` no Postman para ver ou editar produtos de outra filial?"*

1. **O que o entrevistador está avaliando:** Prevenção real contra IDOR / Broken Access Control (BOLA) no servidor.
2. **Resposta técnica recomendada:**
   > "Porque `X-Loja-Id` só é lido para usuários cujo `req.user.role === 'ADMIN'`. No `tenantScope.js`, tanto `resolveReadScope` quanto `resolveWriteStore` fazem um *early return* logo no início para qualquer papel diferente de `ADMIN`, travando obrigatoriamente `lojaId` no valor vindo da sessão autenticada (`req.user.lojaId`) e ignorando completamente query params, body ou header `X-Loja-Id`. E no caso de `ADMIN`, se ele enviar um `X-Loja-Id` pertencente a outra organização, o servidor consulta `prisma.loja.findFirst({ where: { id, organizacaoId } })` e devolve `404` — comprovado inclusive nos 7 cenários da suíte E2E `multitenant_audit.test.mjs`."
3. **O que evitar responder:** *"O seletor de loja não aparece na tela para o gerente"* (esconder botão no React nunca é segurança!).
4. **Possível pergunta de aprofundamento:** *"Por que retornar `404` em vez de `403` quando um `ADMIN` tenta acessar uma loja de outra organização?"* *(Resposta: retornar `403` confirma ao atacante que aquele ID numérico de loja existe em outro cliente da plataforma; `404` evita enumeração cross-tenant.)*

---

### Pergunta 13 — *"Por que você exclui fisicamente o `Usuario` na demissão em vez de usar Soft Delete igual fez em `Produto`?"*

1. **O que o entrevistador está avaliando:** Capacidade de tomar decisões de modelagem baseadas no domínio, e não aplicar "receita de bolo".
2. **Resposta técnica recomendada:**
   > "Porque o ciclo de vida de um produto e o de uma conta de acesso são diferentes. No catálogo, o `Produto` precisa continuar referenciável por `ItemPedido` e `Movimento` e pode ser reativado depois, então Soft Delete (`ativo = false`) é ideal. Já na demissão de um colaborador, manter o registro ativo ou inativo em `Usuario` trava o reuso do e-mail na organização (`@@unique([organizacaoId, email])`), mantém hash de senha e avatar armazenados sem necessidade e exige filtros extras em toda rotina de login e contagem de `ADMIN`. Fazendo Hard Delete de `Usuario` combinado com `ON DELETE SET NULL`, 6 colunas de snapshot congeladas em `Pedido`/`Movimento` e um registro imutável em `RegistroDesligamento`, eu limpo credenciais e mídia na hora e ainda preservo 100% da auditoria financeira e do relatório mensal de desligamento."
3. **O que evitar responder:** *"Fiz assim por acaso"* ou *"Soft delete nunca presta"*.
4. **Possível pergunta de aprofundamento:** *"E se o ex-funcionário for recontratado meses depois com o mesmo e-mail?"* *(Resposta: como o registro anterior foi removido de `Usuario`, o e-mail está livre para um novo cadastro com nova matrícula e novo `id`, mantendo a história antiga separada e rastreável pelo `vendedorRefId` anterior em `RegistroDesligamento`.)*

---

### Pergunta 14 — *"Você guarda JWT no `localStorage`. Por que fez isso e qual o risco real?"*

1. **O que o entrevistador está avaliando:** Domínio real de AppSec Web (XSS vs. CSRF, `localStorage` vs. cookies `HttpOnly`).
2. **Resposta técnica recomendada:**
   > "O risco real é XSS: qualquer código JavaScript injetado na página consegue ler `localStorage`, ao contrário de um cookie `HttpOnly`. Eu usei `localStorage` inicialmente porque o frontend roda na Vercel e a API no Render em domínios diferentes, onde cookies cross-site (`SameSite=None`) enfrentam bloqueios crescentes em navegadores. Hoje eu reduzo a superfície de XSS usando React (escape padrão), `escapeHtml` em todos os 4 geradores PDF A4 e `sanitizeSafeUrl` contra `javascript:`/`data:`. Mas em produção sob domínio customizado unificado (`app.empresa.com` e `api.empresa.com`), a arquitetura ideal é migrar para cookies `HttpOnly; Secure; SameSite=Lax` com *Access Token* curto e *Refresh Token* rotativo."
3. **O que evitar responder:** Dizer que `localStorage` é totalmente seguro contra XSS.
4. **Possível pergunta de aprofundamento:** *"Ao migrar para cookies `HttpOnly`, qual vulnerabilidade passa a exigir atenção extra?"* *(Resposta: **CSRF**, mitigada com `SameSite=Lax/Strict`, validação de `Origin` e/ou token CSRF.)*

---

### Pergunta 15 — *"Por que você colocou `organizacaoId` nas tabelas filhas (`Produto`, `Pedido`, `Movimento`) se todas já têm `lojaId` que aponta para `Organizacao`?"*

1. **O que o entrevistador está avaliando:** Entendimento de desnormalização controlada, planos de execução SQL e segurança multi-tenant.
2. **Resposta técnica recomendada:**
   > "Foi uma desnormalização intencional por performance e defesa em profundidade. Sem `organizacaoId` direto em `Produto`, `Pedido` e `Movimento`, toda consulta no modo 'Todas as Lojas' do `ADMIN` — e toda checagem de isolamento multi-tenant — exigiria um `JOIN "Loja"` obrigatório. Com `organizacaoId` presente diretamente na tabela, eu consigo criar índices compostos começando pela chave do tenant (`[organizacaoId, lojaId, data]`, `[organizacaoId, vendedorRefId, data]`), acelerar agregações de rede e garantir que toda cláusula `WHERE` carregue o filtro de organização diretamente na tabela consultada."
3. **O que evitar responder:** *"Não pensei nisso, coloquei em todas por hábito."*
4. **Possível pergunta de aprofundamento:** *"E qual o cuidado para `produto.organizacaoId` nunca divergir de `produto.loja.organizacaoId`?"* *(Resposta: `resolveWriteStore` e `resolveReadScope` sempre derivam `lojaId` validando pertencimento à `organizacaoId` da sessão no banco antes de gravar — e em nível de banco ainda seria possível impor uma FK composta `(organizacaoId, lojaId)` referenciando `Loja(organizacaoId, id)`.)*

---

### Pergunta 16 — *"No upload de fotos/comprovantes para o Cloudinary, e se o Cloudinary ficar lento ou o banco falhar depois do upload?"*

1. **O que o entrevistador está avaliando:** Tratamento de falhas parciais em integrações externas e vazamento de recursos.
2. **Resposta técnica recomendada:**
   > "Para lentidão ou queda do Cloudinary, eu protegi `uploadToCloudinary` em `cloudinaryConfig.js` com `Promise.race` impondo timeout rígido de **10 segundos**, evitando sockets pendurados, e garanti `fs.unlink` no bloco `finally` para nunca acumular arquivos temporários no disco local do Render.
   >
   > Agora, para o segundo cenário — upload no Cloudinary dar certo e a transação no PostgreSQL falhar logo depois — sendo sincero, hoje existe uma janela de **mídia órfã** na CDN. A correção direta seria adicionar uma compensação no `catch` chamando `deleteFromCloudinary(uploadedUrl)` quando a escrita no banco falhar; e pensando em escala maior, evoluir para *Direct-to-Cloudinary Signed Uploads* combinados a uma rotina periódica de limpeza de ativos não referenciados."
3. **O que evitar responder:** *"O Cloudinary já desfaz o upload se o Prisma der erro"* (falso — não existe transação distribuída entre HTTP externo e PostgreSQL).
4. **Possível pergunta de aprofundamento:** *"Por que você valida tanto a extensão do arquivo quanto o MIME type no `multerConfig.js` — isso é 100% à prova de arquivo malicioso?"* *(Resposta: reduz drasticamente a superfície, mas extensão e MIME vêm do cabeçalho do cliente e podem ser forjados; a defesa mais forte em produção inclui inspecionar os **magic bytes** do arquivo e reprocessar/recodificar imagens na CDN.)*

---

### Pergunta 17 — *"Por que você criou 4 geradores de PDF no frontend em vez de gerar os PDFs no backend com Puppeteer ou PDFKit?"*

1. **O que o entrevistador está avaliando:** Pragmatismo de custo/recursos (RAM/CPU em nuvem) e segurança em HTML dinâmico.
2. **Resposta técnica recomendada:**
   > "Rodar Puppeteer/Headless Chrome no backend consome centenas de megabytes de RAM por instância — inviável e instável em containers enxutos como o Render — além de disputar CPU com as rotas de PDV. Como os 4 relatórios do Estoque.OS (executivo de vendas, ficha de vendedor, desligamento mensal e recibo de pedido) são acionados sob demanda pelo usuário na tela, gerar HTML A4 otimizado para impressão direto no navegador elimina completamente essa carga do servidor, mantém latência quase instantânea e já reutiliza gráficos SVG. O cuidado crítico de segurança foi passar **todos** os campos dinâmicos por `escapeHtml` para evitar XSS na janela de impressão."
3. **O que evitar responder:** *"Não sabia gerar PDF no backend."*
4. **Possível pergunta de aprofundamento:** *"Quando você seria obrigado a mover a geração de PDF para o backend?"* *(Resposta: quando o sistema precisar enviar PDFs anexados automaticamente por e-mail em background, assinar digitalmente o PDF no servidor ou arquivar uma cópia imutável oficial no storage em nuvem.)*

---

### Pergunta 18 — *"Se você fosse contratar outro dev para evoluir o Estoque.OS amanhã, qual seria a primeira sprint técnica (sem novas features de negócio)?"*

1. **O que o entrevistador está avaliando:** Visão de engenharia, priorização baseada em impacto/risco e capacidade técnica de planejamento.
2. **Resposta técnica recomendada:**
   > "Eu montaria uma sprint focada em ganhos rápidos de performance, consistência e qualidade contínua:
   > 1. **Quick wins imediatos de performance:** corrigir o `delay(1000)` fixo no `apiClient.js` (ganho instantâneo de 1s em toda navegação), migrar as 2 chamadas `fetch()` legadas de `EditarItem.jsx` e aplicar `React.lazy` para quebrar o bundle de ~1 MB.
   > 2. **Hardening de banco e API:** criar o endpoint SQL agregado `GET /movements/flow-summary` para remover `limit=all`, trocar os loops `for ... await` de `createOrder` por `createMany` + update em lote, adicionar limpeza compensatória de mídia no Cloudinary em erro de transação e adicionar `@db.VarChar` no `schema.prisma`.
   > 3. **Qualidade e medição:** montar pipeline CI no GitHub Actions rodando `ESLint`, build e a suíte E2E `multitenant_audit.test.mjs`, mais um benchmark HTTP reproduzível (`k6`/`autocannon`) para registrar os números reais pós-otimização."
3. **O que evitar responder:** *"Reescrever tudo em Go/NestJS"* ou *"Colocar Kubernetes e Kafka"*.
4. **Possível pergunta de aprofundamento:** *"E se o objetivo da sprint seguinte fosse preparar o backend para rodar em 3 réplicas com alta disponibilidade?"* *(Resposta: introduzir Redis compartilhado para `userCache`, `namesCache`, chaves de idempotência e `rate-limit-redis`, configurar cookies `HttpOnly` sob domínio unificado e mover uploads para envio direto assinado ao Cloudinary.)*

---

## Parte 2 — Roteiro da Simulação Interativa de Entrevista

Quando você quiser praticar comigo aqui no chat, vamos conduzir uma **simulação real de entrevista técnica**, seguindo estas regras rigorosas:

1. **Uma pergunta por vez**, em tom de entrevistador técnico exigente (sem aliviar).
2. **Você responde com suas próprias palavras** (como se estivesse falando ao vivo na entrevista).
3. **Após cada resposta sua, eu entrego:**
   - **Nota de Domínio Técnico (0 a 10)** + avaliação direta;
   - **Pontos fortes** que você vendeu bem;
   - **Imprecisões ou riscos** na sua fala (se houve erro técnico ou afirmação fora do código real);
   - **Versão refinada e mais convincente** da sua resposta;
   - **Pergunta de aprofundamento (*follow-up*)** pressionando exatamente no ponto que você mencionou — como acontece em entrevistas de verdade.

### Estrutura das 5 Rodadas da Simulação
- **Rodada 1 — Abertura e Venda Técnica:** Pitch do projeto, problema resolvido, proposta de valor e arquitetura em alto nível.
- **Rodada 2 — Deep Dive de Concorrência e Banco de Dados:** `FOR UPDATE` ordenado, `FOR UPDATE OF p`, `Idempotency-Key`, snapshots, demissão física auditável e N+1 com `$queryRaw`.
- **Rodada 3 — Multi-Tenancy, Segurança e Runtime:** `tenantScope.js`, RBAC, `userCache` com invalidação ativa, JWT `HS256` vs `localStorage`, AppSec (XSS, Formula Injection, Path Traversal) e Event Loop (`bcryptjs` / `ExcelJS`).
- **Rodada 4 — Trade-offs de Tecnologia e Arquitetura:** Por que sem Redis hoje, Express 5 vs Fastify, Monólito Modular vs Microsserviços, Prisma + `$queryRaw` e filas/workers futuros.
- **Rodada 5 — Cenários de Crise, Gargalos e Escala:** Queda do Neon/Cloudinary, 10 mil requisições simultâneas, limitações reais do código (`delay(1000)`, `limit=all`, loops em `createOrder`) e plano de evolução.

> **Como começar agora:** basta responder no chat: **"Pode começar a simulação!"**
