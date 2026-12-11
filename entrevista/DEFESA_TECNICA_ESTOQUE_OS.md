# Guia de Defesa Técnica para Entrevistas — Estoque.OS

> **Finalidade:** Material de preparação técnica e estratégica para entrevistas de Engenharia de Software (técnica e RH/gestor), baseado exclusivamente no código-fonte real, modelagem Prisma/PostgreSQL e documentação verificada do projeto **Estoque.OS**.
>
> **Regra de ouro deste guia:** tudo o que é apresentado como implementado foi comprovado no código do repositório. Recursos que **não existem** no projeto (como Redis, filas/workers dedicados, microsserviços, CI/CD automatizado ou cookies `HttpOnly`) são explicitamente diferenciados como **decisões de escopo atual** ou **evoluções futuras**.

---

## Sumário

1. [Parte 1 — Vender o Projeto (Apresentação, Valor e Diferenciais)](#parte-1--vender-o-projeto-apresentação-valor-e-diferenciais)
2. [Parte 2 — Funcionamento de Ponta a Ponta e Arquitetura](#parte-2--funcionamento-de-ponta-a-ponta-e-arquitetura)
3. [Parte 3 — Banco de Dados, Modelagem e Concorrência](#parte-3--banco-de-dados-modelagem-e-concorrência)
4. [Parte 4 — Justificativa das Tecnologias e Decisões de Engenharia](#parte-4--justificativa-das-tecnologias-e-decisões-de-engenharia)
5. [Parte 5 — Respostas Prontas para Entrevistas](#parte-5--respostas-prontas-para-entrevistas)
6. [Parte 6 — Gargalos, Limitações Reais e Plano de Evolução](#parte-6--gargalos-limitações-reais-e-plano-de-evolução)
7. [Parte 7 — Preparação para Perguntas Difíceis (Enrascadas)](#parte-7--preparação-para-perguntas-difíceis-enrascadas)
8. [Parte 8 — Roteiro para Simulação de Entrevista](#parte-8--roteiro-para-simulação-de-entrevista)

---

# Parte 1 — Vender o Projeto (Apresentação, Valor e Diferenciais)

## 1.1 Resposta Natural para: *"Conte um pouco sobre um projeto seu e explique como ele funciona."*

> *"Um dos projetos mais completos que desenvolvi recentemente é o **Estoque.OS**, um SaaS B2B full-stack de gestão de estoque, pedidos multi-item e equipes pensado para redes varejistas e comércios que operam com uma ou múltiplas filiais.*
>
> *O problema que eu quis resolver é bem comum no varejo pequeno e médio: empresas começam em planilhas soltas ou sistemas simples que não suportam crescimento para mais de uma loja, sofrem com furos de estoque quando dois vendedores fecham pedidos ao mesmo tempo, perdem histórico financeiro quando um funcionário é demitido ou um produto muda de preço, e não conseguem separar o que o dono da rede vê do que o gerente da filial ou o operador de balcão pode acessar.*
>
> *Para resolver isso, estruturei o sistema em uma hierarquia **Organização (Rede) -> Múltiplas Lojas (Filiais)**, com isolamento lógico rigoroso no PostgreSQL e isolamento físico das imagens e comprovantes em pastas dedicadas no Cloudinary. Na parte de acesso, separei a autenticação em dois portais — um corporativo para `ADMIN` e outro operacional para `GERENTE` e `OPERADOR` — com RBAC validado sempre no servidor.*
>
> *Tecnicamente, o que mais me orgulha nesse projeto são quatro decisões de engenharia. Primeiro, a integridade de estoque sob concorrência: quando um carrinho multi-item é fechado ou estornado, tudo roda em transação no PostgreSQL com bloqueio pessimista (`SELECT ... FOR UPDATE`) com os IDs dos produtos ordenados de forma determinística para evitar tanto race conditions quanto deadlocks, além de idempotência contra clique duplo. Segundo, a precisão financeira e preservação de histórico: todos os valores usam `Decimal(10, 2)` com preços congelados no momento da venda e um modelo de demissão que exclui fisicamente a conta do colaborador sem perder um centavo do histórico contábil, graças a snapshots imutáveis e uma tabela dedicada de desligamento. Terceiro, performance real em nuvem: identifiquei e eliminei gargalos de N+1 movendo rankings e métricas pesadas para agregações em SQL nativo com índices compostos multi-tenant, além de um cache em memória com invalidação imediata para cortar a latência WAN da validação de sessão. E quarto, atenção real a segurança e operação em produção — rate limit em três níveis, JWT travado em `HS256`, sanitização contra XSS em relatórios PDF e Formula Injection em planilhas Excel/CSV, logs estruturados com Correlation ID e Graceful Shutdown."*

---

## 1.2 Mapa de Valor do Projeto (Resumo Rápido para Consulta)

- **Problema real resolvido:** elimina planilhas manuais (importa/exporta até 5.000 produtos em `.xlsx`/`.csv`), evita furos de estoque e duplicidade em vendas concorrentes, garante integridade histórica/contábil após reajustes ou demissões e impõe governança por cargo e filial.
- **Proposta de valor:** funcionar como um ERP/PDV leve na nuvem pronto para multi-filial, com baixo custo operacional (deploy em Vercel + Render + NeonDB + Cloudinary, sem depender de infraestrutura cara ou microserviços prematuros).
- **Principais componentes:**
  - **Backend (`backend/`):** API REST em Node.js (ESM) + Express 5 + Prisma ORM + PostgreSQL (Neon), com 57 rotas HTTP organizadas em monólito modular em camadas.
  - **Frontend (`frontend/`):** SPA em React 19 + Vite + Zustand + Tailwind CSS + Recharts + Framer Motion, com portais separados (`/admin/login` e `/login`), seletor global de filial e 4 geradores de PDF A4.
  - **Armazenamento de mídia:** Cloudinary com segregação por tenant (`estoque-os/organizacoes/<org>/lojas/<loja>/<subpasta>`).
  - **Qualidade comprovada:** suíte E2E real (`multitenant_audit.test.mjs`) com 7/7 cenários passando contra API + PostgreSQL Neon, 9 migrações versionadas e `ESLint` zerado.
- **Conhecimentos de Engenharia de Software aplicados:** arquitetura Multi-Tenant, RBAC, transações ACID, lock pessimista com ordenação determinística (prevenção de deadlock), idempotência, modelagem com snapshots históricos, otimização SQL (`$queryRaw` + índices compostos), cache com invalidação em escrita, AppSec (OWASP: XSS, Path Traversal, Formula Injection, algoritmo JWT estrito, rate limiting), observabilidade (Pino JSON + `X-Request-Id`) e Graceful Shutdown.

---

## 1.3 Diferenciais Técnicos do Projeto

### Diferencial 1 — Controle de Concorrência e Prevenção de Deadlocks em Pedidos Multi-Item
1. **Problema existente:** dois vendedores fecham carrinhos simultâneos contendo o mesmo produto com poucas unidades em estoque (causando saldo negativo ou *lost update*), ou duas transações travam os mesmos produtos em ordens inversas (Transação A trava Produto 1 e espera Produto 2; Transação B trava Produto 2 e espera Produto 1), gerando deadlock no banco.
2. **Como o projeto resolve (`orderService.js`):**
   - Agrupa itens repetidos do carrinho em um `Map` e ordena os IDs de forma crescente (`sort((a, b) => a.produtoId - b.produtoId)`).
   - Abre `prisma.$transaction` e executa `SELECT ... FROM "Produto" WHERE id = ANY(...) AND "organizacaoId" = ... AND "lojaId" = ... ORDER BY id ASC FOR UPDATE`.
   - Valida produto ativo e saldo disponível **somente após** adquirir o lock no PostgreSQL.
   - O mesmo princípio é aplicado em `cancelOrder` (lock no `Pedido` e depois nos `Produto` ordenados por `id ASC`) e em `adjustProductStock` (`productService.js`).
3. **Conceitos de Engenharia de Software:** ACID, Lock Pessimista (`SELECT ... FOR UPDATE`), Prevenção de Deadlock por Ordenação Determinística de Recursos (*Lock Ordering*).
4. **Como apresentar ao entrevistador:**
   *"Em sistemas de estoque, apenas ler a quantidade e depois dar `UPDATE` abre brecha para race condition. No Estoque.OS, toda criação ou estorno de pedido roda em transação com `SELECT ... FOR UPDATE`, e eu ordeno explicitamente os IDs dos produtos em ordem crescente antes de travar as linhas. Isso garante que transações concorrentes adquiram locks sempre na mesma ordem, eliminando deadlocks circulares."*

### Diferencial 2 — Proteção Contra Duplicidade (Idempotência + Debounce)
1. **Problema existente:** instabilidade de rede, timeout no cliente ou clique duplo do operador no balcão pode disparar a mesma venda duas vezes e debitar o estoque em dobro.
2. **Como o projeto resolve (`orderService.js` e `productService.js`):**
   - Suporte a `Idempotency-Key` com escopo isolado por tenant (`${orgId}:${lojaId}:${idempotencyKey}`) e TTL de 10 minutos.
   - Se a mesma chave chegar enquanto a transação ainda está rodando (`status: "PROCESSING"`), o servidor rejeita com HTTP `409 Conflict`. Se já terminou (`status: "DONE"`), devolve o resultado já processado sem reexecutar a escrita.
   - No ajuste unitário (`productService.js`), há ainda um debounce em memória de janela curta (`recentOperations`) baseado em `${orgId}_${userId}_${produtoId}_${tipo}_${qty}`.
3. **Conceitos de Engenharia de Software:** Idempotência em APIs REST, controle de reentrância, consistência em requisições repetidas.
4. **Como apresentar ao entrevistador:**
   *"Como a API fica hospedada em nuvem sujeita a latência ou clique duplo de operador, adicionei suporte a `Idempotency-Key` isolada por organização e loja. Enquanto o pedido está em processamento, uma requisição duplicada recebe `409`; se já concluiu, devolvemos o pedido original em vez de baixar o estoque duas vezes."*

### Diferencial 3 — Isolamento Multi-Organização e Multi-Filial Centralizado no Servidor
1. **Problema existente:** em sistemas multi-tenant, um único endpoint que confia no `lojaId` vindo do frontend ou esquece de filtrar por `organizacaoId` pode vazar dados de outra empresa (*IDOR / Broken Access Control*).
2. **Como o projeto resolve (`tenantScope.js`, `authMiddleware.js`, `roleMiddleware.js`):**
   - Todo controller passa obrigatoriamente por `resolveReadScope(req)` (leitura) ou `resolveWriteStore(req)` (escrita).
   - Para `GERENTE` e `OPERADOR`, qualquer `lojaId` enviado via query, body ou header `X-Loja-Id` é **ignorado** — o escopo é travado em `req.user.lojaId` vindo do banco/cache de sessão.
   - Para `ADMIN`, o cabeçalho `X-Loja-Id` é validado no banco confirmando pertencimento à `organizacaoId` da sessão; se for de outra empresa, responde `404` (evitando enumeração de existência cross-tenant).
   - Para `OPERADOR`, consultas de pedidos, movimentações e relatórios travam adicionalmente `vendedorRefId = req.user.id`.
   - Mídias no Cloudinary seguem o caminho segregado `estoque-os/organizacoes/<org>/lojas/<loja>/<subpasta>`.
3. **Conceitos de Engenharia de Software:** Multi-Tenancy (Shared Database, Shared Schema com isolamento lógico), RBAC, Defense in Depth, prevenção de IDOR.
4. **Como apresentar ao entrevistador:**
   *"Eu centralizei a resolução de tenant em um utilitário dedicado (`tenantScope.js`) com duas portas claras: leitura e escrita. O backend nunca confia no frontend para decidir qual loja um gerente ou operador está acessando; só o `ADMIN` pode alternar filiais via `X-Loja-Id`, e mesmo assim toda troca é validada contra a organização da sessão no banco."*

### Diferencial 4 — Demissão Física Auditável Sem Quebra de Histórico Contábil
1. **Problema existente:** apagar um usuário do banco normalmente quebra chaves estrangeiras ou apaga suas vendas passadas; por outro lado, manter o usuário eternamente na tabela principal pode travar reuso de e-mail e poluir listas operacionais.
2. **Como o projeto resolve (`schema.prisma`, `userService.js`):**
   - `Pedido` e `Movimento` mantêm FK opcional para `Usuario` com `onDelete: SetNull`, **combinada** com colunas de snapshot imutáveis (`vendedorRefId`, `vendedorNomeSnapshot`, `vendedorEmailSnapshot`, `vendedorMatriculaSnapshot`, `vendedorDataAdmissaoSnapshot`, `vendedorDataDesligamentoSnapshot`).
   - Ao demitir (`DELETE /users/:id`), tudo acontece em transação: grava-se o carimbo de desligamento nos registros históricos, persiste-se o dossiê permanente em `RegistroDesligamento`, remove-se fisicamente o registro de `Usuario`, limpa-se o avatar no Cloudinary, invalida-se o cache de sessão e gera-se o Relatório Final Mensal (reemissível depois via `GET /users/:refId/dismissal-report`).
3. **Conceitos de Engenharia de Software:** Imutabilidade de histórico contábil, Snapshot Pattern, Integridade Referencial com `ON DELETE SET NULL`, Auditoria.
4. **Como apresentar ao entrevistador:**
   *"Um dilema clássico em ERPs é o que fazer quando um vendedor é demitido. Eu separei o ciclo de vida de autenticação do histórico contábil: a conta de login e o avatar são removidos fisicamente liberando o e-mail, a FK vira `NULL` sem quebrar integridade, e os pedidos/movimentos preservam snapshots congelados junto com a tabela `RegistroDesligamento`. Assim o faturamento histórico e o ranking com ex-funcionários continuam 100% íntegros."*

### Diferencial 5 — Motor Nativo de Planilhas `.xlsx`/`.csv` em Duas Fases com Prevenção de Formula Injection
1. **Problema existente:** importação em massa costuma falhar no meio do arquivo deixando dados parcialmente gravados, ou exportar células começando com `=`, `+`, `-`, `@` que executam fórmulas maliciosas ao abrir no Excel.
2. **Como o projeto resolve (`productSpreadsheetService.js`, `sanitizers.js`):**
   - Implementado nativamente em Node.js com `ExcelJS` (sem precisar subir serviço Python separado), com teto explícito de `5.000` linhas e `2 MB`.
   - Fluxo em duas etapas: `mode=preview` (valida tudo em memória e mostra erros e novas categorias/fornecedores sem tocar no banco) e `mode=commit` (grava tudo atomicamente em `prisma.$transaction`, ou aborta tudo com `400`).
   - Na exportação, `sanitizeSpreadsheetCell` neutraliza Formula Injection.
3. **Conceitos de Engenharia de Software:** Transação All-or-Nothing, Dry-Run/Preview Validation, Segurança contra CSV/Excel Formula Injection.
4. **Como apresentar ao entrevistador:**
   *"Para migração de estoque de planilhas, evitei importar linha a linha sem proteção. Criei um fluxo de duas fases em Node com ExcelJS: primeiro um `preview` em memória que aponta exatamente as linhas com erro e novas categorias, e depois um `commit` atômico em transação. Na exportação, todas as células passam por sanitização contra Formula Injection."*

### Diferencial 6 — Hardening de Segurança (AppSec) e Confiabilidade Operacional
1. **Problema existente:** APIs de portfólio frequentemente deixam falhas clássicas (JWT aceitando `alg: none`, vazamento de stack trace, upload sem validar MIME, XSS em PDFs HTML, queda abrupta cortando conexões de banco).
2. **Como o projeto resolve (`index.js`, `authMiddleware.js`, `multerConfig.js`, `cloudinaryConfig.js`, `errorHandler.js`, `requestLogger.js`):**
   - Fail-fast no boot em produção se `JWT_SECRET` for ausente ou menor que 16 caracteres.
   - `jwt.verify` travado em `{ algorithms: ["HS256"] }` + regex estrito `^Bearer\s+(\S+)$`.
   - `app.set("trust proxy", 1)` para que o Rate Limiter em 3 níveis (`400/15min` global, `25/15min` login, `15/1h` registro) identifique o IP real atrás do proxy do Render.
   - Uploads com validação dupla (regex de extensão ancorada + whitelist de MIME) + nomes aleatórios com `crypto.randomBytes` + timeout de 10s no Cloudinary (`Promise.race`) + limpeza garantida do temporário no `finally` + proteção contra Path Traversal (`removeLocalUploadIfSafe`).
   - `escapeHtml` nos 4 geradores de PDF A4 e supressão de detalhes internos em erros 500 não-operacionais no `errorHandler.js`.
   - Logs estruturados em JSON com `Pino` + Correlation ID (`X-Request-Id` UUID v4) + `Graceful Shutdown` (`SIGTERM`/`SIGINT` fechando servidor HTTP e executando `prisma.$disconnect()`).
3. **Conceitos de Engenharia de Software:** AppSec/OWASP, Observabilidade (Structured Logging + Request Correlation), Graceful Shutdown, Fail-Fast Configuration.
4. **Como apresentar ao entrevistador:**
   *"Tratei o projeto como algo que realmente roda em nuvem, não só em `localhost`. Isso significou configurar `trust proxy` para o rate limit não bloquear todos os usuários atrás do proxy do Render, travar o algoritmo do JWT em `HS256`, rastrear requisições com `X-Request-Id` em logs JSON com Pino e garantir Graceful Shutdown para não abandonar conexões abertas no Neon durante deploys."*

---

# Parte 2 — Funcionamento de Ponta a Ponta e Arquitetura

## 2.1 Arquitetura Geral da Aplicação

O Estoque.OS segue uma arquitetura **Cliente-Servidor desacoplada**:
- **Frontend (SPA em React 19 + Vite, hospedado na Vercel):** responsável por renderização, estado de sessão/escopo (`Zustand`), roteamento protegido por portal/cargo (`ProtectedRoute.jsx`) e geração de relatórios imprimíveis PDF A4 no navegador.
- **Backend (Monólito Modular RESTful em Node.js + Express 5, hospedado no Render):** concentra 100% das regras de negócio, autenticação, autorização RBAC, resolução de escopo multi-tenant, controle de concorrência, integração com banco e mídia.
- **Persistência e Serviços Externos:**
  - **PostgreSQL gerenciado no NeonDB** (acessado via Prisma ORM usando o endpoint com pooler PgBouncer).
  - **Cloudinary CDN** (armazenamento de fotos de produtos, avatares e comprovantes em imagem/PDF).

### Organização em Camadas do Backend

```text
Requisição HTTP (Cliente / Frontend Vercel)
  -> Camada de Entrada e Segurança Global (index.js)
       helmet -> cors -> express.json(1mb) -> requestLogger (X-Request-Id + Pino) -> apiLimiter (400/15m)
  -> Camada de Roteamento (routes/*.js)
       rateLimit específico (/auth) -> authMiddleware (JWT HS256 + userCache) -> permit(roles) -> validateRequest / multer
  -> Camada de Controle (controllers/*.js)
       Extrai parâmetros HTTP -> resolve escopo via tenantScope (resolveReadScope / resolveWriteStore) -> delega ao Service
  -> Camada de Regras de Negócio (services/*.js)
       Validações de domínio -> Idempotência / Cache -> Transações ACID -> Locks FOR UPDATE -> Prisma ORM / $queryRaw
  -> Camada de Persistência e Mídia Externa
       PostgreSQL (Neon Pooler) e Cloudinary SDK (com timeout 10s e cleanup em finally)
  -> Camada de Tratamento Global de Erros (utils/errorHandler.js)
       Normaliza AppError, MulterError e erros Prisma (P2002/P2025/P2003) -> loga com requestId -> responde JSON seguro
```

### Organização do Frontend e Comunicação com o Backend

```text
Ação do Usuário na Tela (Pages / Modais)
  -> Zustand Stores (useAuthStore, useTenantStore, useUserStore, useThemeStore)
  -> Módulos de API (services/api/*.api.js)
  -> Cliente HTTP Centralizado (services/api/apiClient.js)
       Lê token JWT ("auth-token") e filial selecionada ("tenant-scope") no localStorage
       -> Injeta headers: Authorization: Bearer <jwt> e X-Loja-Id: <id>
       -> Aciona feedback de cold-start (serverToast.js)
       -> Envia Fetch API para a API REST (VITE_API_BASE_URL)
  -> Tratamento de Resposta (handleResponse)
       Se HTTP 401 (fora das telas de login): limpa sessão e redireciona para /admin/login ou /login
       Se erro HTTP: propaga Error com status e payload para feedback em ModalMensagem / toast
       Se sucesso: devolve JSON (ou Blob para download de .xlsx/.csv)
```

> **Nota de transparência arquitetural:** o backend utiliza camadas `Routes -> Middlewares -> Controllers -> Services -> Prisma ORM`. Não existe uma camada separada de `Repositories` abstraindo o Prisma — o próprio Prisma Client atua como camada de acesso a dados dentro dos Services, uma escolha deliberada para manter a base enxuta e evitar boilerplate redundante num monólito modular desse porte.

---

## 2.2 Processamento Síncrono vs. Assíncrono

- **O que é síncrono no ciclo HTTP hoje:** todas as operações principais da API — autenticação, CRUDs, criação/estorno de pedidos, upload de mídia para Cloudinary (com timeout rígido de 10s), importação/exportação de planilhas (`ExcelJS`) e agregações de relatório — executam de forma assíncrona no Event Loop do Node.js (`async/await`), porém **dentro do mesmo ciclo requisição-resposta HTTP**.
- **O que roda em background no processo Node.js:** apenas rotinas leves de limpeza de memória via `setInterval(...).unref()` para expirar entradas antigas de `userCache` (a cada 30s), `orderIdempotencyStore` e `idempotencyStore`/`recentOperations` (a cada 5 min). O `.unref()` garante que esses timers não impeçam o processo de encerrar durante o Graceful Shutdown.
- **O que NÃO está implementado hoje:** não há filas externas (RabbitMQ, BullMQ, SQS, Kafka) nem processos workers separados. Isso é uma decisão de simplicidade operacional adequada ao volume atual — e na Parte 4 e Parte 6 mostramos exatamente quando faria sentido introduzi-los.

---

## 2.3 Fluxos Críticos de Ponta a Ponta (Em Texto com Setas)

### Fluxo A — Autenticação Multi-Organização com Portais Separados (`POST /auth/login`)

```text
Usuário preenche email + senha no portal (/admin/login ou /login)
  -> Frontend envia POST /auth/login com { email, senha, portal: "admin" | "loja", organizacaoSlug? }
  -> loginLimiter verifica cota do IP (25 req / 15 min)
  -> validateRequest garante presença de email e senha
  -> authController delega para authService.authenticateUser
  -> Banco busca usuário(s) pelo email (ou par organizacaoId + email se slug informado)
  -> bcrypt.compare valida a senha contra o hash (custo 10)
  -> Filtro de portal:
       portal === "admin" e usuário não é ADMIN -> HTTP 403 orientando para /login
       portal === "loja"  e usuário é ADMIN     -> HTTP 403 orientando para /admin/login
  -> Verificação Multi-Organização:
       Se o mesmo email/senha existir em 2+ organizações ativas e não houver slug selecionado:
       -> Retorna { requiresOrgSelection: true, organizations: [...] }
       -> Usuário escolhe a empresa na tela -> reenvia POST /auth/login com organizacaoSlug
  -> Validação de estado funcional:
       situacao === SUSPENSO ou FERIAS -> HTTP 403
       organizacao.ativo === false     -> HTTP 403
       não-ADMIN e loja.ativo === false -> HTTP 403
  -> buildSessionPayload assina JWT (HS256, expiração 8h) e sanitiza objeto do usuário (sem hash de senha)
  -> Se ADMIN: anexa lista de lojas da organização na resposta
  -> Frontend persiste token no useAuthStore e libera navegação para /dashboard
```

### Fluxo B — Autorização e Resolução de Tenant em Qualquer Rota Protegida

```text
Requisição autenticada chega com Authorization: Bearer <token> (+ opcional X-Loja-Id)
  -> requestLogger cria/propaga X-Request-Id (UUID v4) e marca timestamp inicial
  -> authMiddleware:
       Valida formato estrito /^Bearer\s+(\S+)$/i -> senão 401
       -> jwt.verify(token, JWT_SECRET, { algorithms: ["HS256"] }) -> senão 401
       -> Verifica userCache em memória (TTL 60s):
            Cache HIT  -> injeta req.user direto (economiza ~140ms de ida ao Neon) -> next()
            Cache MISS -> consulta prisma.usuario.findUnique (com organizacao e loja)
                       -> bloqueia se conta removida (401), SUSPENSO/FERIAS (403) ou org/loja inativa (403)
                       -> salva no userCache -> injeta req.user -> next()
  -> roleMiddleware (permit(...roles)):
       Confere se req.user.role está na lista permitida -> senão 403
  -> Controller chama tenantScope:
       Em leitura (resolveReadScope):
         Não-ADMIN -> trava em req.user.lojaId (ignora X-Loja-Id)
         ADMIN     -> "all"/vazio = rede inteira (lojaId: null) | ID numérico = valida pertencimento na org (senão 404)
       Em escrita (resolveWriteStore):
         Não-ADMIN -> confirma loja ativa no banco (senão 403)
         ADMIN     -> valida loja alvo ativa (senão 400/404); se em "Todas as Lojas", auto-seleciona só se existir 1 loja ativa, senão exige seleção (400)
  -> Service executa regra de negócio sempre filtrando por organizacaoId (e lojaId/vendedorRefId quando aplicável)
  -> res.on('finish') no requestLogger grava log JSON no Pino com requestId, status, durationMs e usuário
```

### Fluxo C — Ciclo de Vida de um Pedido Multi-Item (`POST /orders`)

```text
Vendedor monta carrinho no ModalPedidoMultiItem e envia POST /orders (com Idempotency-Key e comprovante opcional)
  -> authMiddleware valida sessão -> Multer valida comprovante (extensão + MIME, máx. 5MB)
  -> orderController resolve loja alvo via resolveWriteStore(req)
  -> Se houver arquivo de comprovante:
       uploadToCloudinary envia para estoque-os/organizacoes/<org>/lojas/<loja>/comprovantes (timeout 10s)
       -> bloco finally remove arquivo temporário local com fs.unlink
  -> orderService.createOrder:
       1. Normaliza tipo (VENDA ou REPOSICAO) e valida itens inteiros positivos
       2. Agrupa itens duplicados do carrinho em Map e ordena por produtoId ASC (previne deadlocks)
       3. Valida fornecedor opcional confirmando pertencimento à mesma loja
       4. Checa idempotência por chave `${orgId}:${lojaId}:${idempotencyKey}` (TTL 10 min):
            Se PROCESSING -> HTTP 409 Conflict
            Se DONE       -> retorna o pedido já salvo sem reprocessar
            Senão         -> marca como PROCESSING
       5. Abre prisma.$transaction:
            -> Executa SELECT ... FROM "Produto" WHERE id = ANY(...) AND organizacaoId/lojaId ORDER BY id ASC FOR UPDATE
            -> Para cada produto já travado: verifica existência (404), ativo === true (400) e saldo >= qtd em VENDA (400)
            -> Calcula subtotais e valorTotal em precisão de 2 casas decimais e congela preço unitário
            -> Sanitiza comprovanteUrl (sanitizeSafeUrl)
            -> Insere registro em Pedido (com snapshots do vendedor e código PED-XXXXXX-NNN)
            -> Insere itens em ItemPedido (com produtoNomeSnapshot, precoUnitario, subtotal)
            -> Atualiza saldo em Produto
            -> Insere espelho contábil no livro-razão Movimento (estorno: false, snapshots do vendedor)
            -> Commit da transação (se qualquer passo falhar: rollback total + remove chave de PROCESSING)
       6. Atualiza idempotencyStore para status DONE com o pedido criado
  -> Controller responde HTTP 201 com o pedido completo
```

### Fluxo D — Estorno / Cancelamento Supervisionado (`POST /orders/:id/cancel`)

```text
ADMIN ou GERENTE aciona cancelamento de pedido com motivo opcional
  -> authMiddleware -> permit("ADMIN", "GERENTE") (OPERADOR recebe 403 imediato)
  -> orderService.cancelOrder abre prisma.$transaction:
       1. SELECT ... FROM "Pedido" WHERE id = ... AND organizacaoId = ... (e lojaId se GERENTE) FOR UPDATE
       2. Se não encontrado -> 404 | Se já status === CANCELADO -> 400
       3. Carrega ItemPedido ordenados por produtoId ASC
       4. SELECT ... FROM "Produto" WHERE id = ANY(...) AND lojaId = ... ORDER BY id ASC FOR UPDATE
       5. Calcula delta reverso (VENDA devolve ao estoque; REPOSICAO retira do estoque)
            Se estorno de REPOSICAO deixaria saldo < 0 -> aborta com 400 (rollback)
       6. Atualiza saldo de cada Produto
       7. Grava Movimento inverso com estorno = true (automaticamente ignorado por métricas financeiras e rankings)
       8. Atualiza Pedido: status = CANCELADO, statusPagamento = ESTORNADO, canceladoPorRefId, canceladoPorNome, canceladoEm, motivoCancelamento
  -> Commit atômico -> retorna pedido atualizado
```

### Fluxo E — Demissão de Colaborador Preservando Histórico (`DELETE /users/:id`)

```text
ADMIN solicita desligamento do colaborador (com dataDemissao e motivo opcionais)
  -> authMiddleware -> permit("ADMIN")
  -> userService valida governança: bloqueia autoexclusão e remoção do último ADMIN ATIVO da organização
  -> Abre prisma.$transaction:
       1. Atualiza snapshots históricos em Pedido e Movimento do vendedor (vendedorDataDesligamentoSnapshot e matrícula cancelada)
       2. Faz upsert em RegistroDesligamento (vendedorRefId, nome, email, matrícula, loja, admissão, demissão, motivo)
       3. Consulta vendas e pedidos do período trabalhado para montar o relatório final
       4. Executa prisma.usuario.delete (exclusão física -> FKs em Pedido/Movimento viram NULL via ON DELETE SET NULL)
  -> Pós-transação:
       cleanupStoredMedia remove avatar do Cloudinary (ou pasta local validada)
       -> invalidateUserCache(targetId) derruba acesso imediato de tokens ainda válidos
       -> buildDismissalReportPayload compila resumo mensal de vendas entre admissão e demissão
  -> Retorna confirmação + relatório pronto para impressão PDF A4 (reemissível em GET /users/:refId/dismissal-report)
```

---

## 2.4 Versão Resumida da Arquitetura (Pitch de 1 a 2 Minutos para Entrevista)

> *"Na arquitetura, o Estoque.OS é dividido em uma SPA React com Vite e Zustand no frontend e um monólito modular REST em Node.js com Express 5 e Prisma no backend, conectado a um PostgreSQL no Neon e ao Cloudinary para mídias.*
>
> *Toda requisição passa por um pipeline bem definido: segurança HTTP com Helmet, CORS e Rate Limit, depois um logger estruturado com Pino que injeta um `X-Request-Id` único para rastreabilidade. Nas rotas protegidas, o `authMiddleware` valida o JWT em `HS256` e consulta um cache em memória de 60 segundos — invalidado na hora quando alguém é suspenso, demitido ou tem a loja inativada — para evitar bater no banco a cada chamada.*
>
> *Em seguida, o `roleMiddleware` aplica RBAC (`ADMIN`, `GERENTE`, `OPERADOR`) e cada controller resolve o isolamento multi-tenant através de um módulo central (`tenantScope.js`), que trava gerentes e operadores na própria loja e valida o cabeçalho `X-Loja-Id` quando o administrador alterna de filial.*
>
> *Por fim, os services concentram as regras de negócio: operações simples usam Prisma ORM, consultas analíticas e rankings usam SQL nativo (`$queryRaw`) para evitar N+1, e operações críticas como fechamento e estorno de pedidos rodam em transação com `SELECT ... FOR UPDATE` ordenado por ID e suporte a `Idempotency-Key`, garantindo integridade total do estoque."*

---

# Parte 3 — Banco de Dados, Modelagem e Concorrência

## 3.1 Modelo de Dados, Entidades e Cardinalidade (`schema.prisma`)

O banco roda em **PostgreSQL (Neon)** com **10 tabelas principais**, **4 enums** (`Role`, `MovimentoTipo`, `PedidoStatus`, `SituacaoFuncionario`) e **9 migrações SQL versionadas**.

### Relacionamentos e Cardinalidades Principais

```text
Organizacao (1) -> (N) Loja                 [onDelete: Cascade]
Organizacao (1) -> (N) Usuario              [onDelete: Cascade]
Organizacao (1) -> (N) RegistroDesligamento [onDelete: Cascade]
Organizacao (1) -> (N) Categoria / Fornecedor / Produto / Pedido / Movimento [onDelete: Cascade]

Loja (1) -> (N) Usuario                     [onDelete: SetNull | lojaId opcional para ADMIN global]
Loja (1) -> (N) Categoria / Fornecedor / Produto / Pedido / Movimento [onDelete: Cascade]

Categoria (1)  -> (N) Produto               [categoriaId opcional]
Fornecedor (1) -> (N) Produto / Pedido      [fornecedorId opcional; em Pedido usa onDelete: SetNull]

Pedido (1)  -> (N) ItemPedido               [onDelete: Cascade]
Pedido (1)  -> (N) Movimento                [onDelete: SetNull; movimento também pode existir por ajuste unitário sem pedido]
Produto (1) -> (N) ItemPedido / Movimento   [integridade protegida: DELETE com histórico vira Soft Delete no service]

Usuario (1) -> (N) Pedido / Movimento       [onDelete: SetNull + snapshots imutáveis do vendedor]
```

## 3.2 Normalização vs. Desnormalização Intencional

O schema é majoritariamente normalizado (3FN) para entidades cadastrais (`Organizacao`, `Loja`, `Categoria`, `Fornecedor`, `Produto`, `Usuario`), mas aplica **três desnormalizações intencionais e muito bem justificadas**:

1. **`organizacaoId` replicado nas tabelas filhas (`Produto`, `Categoria`, `Fornecedor`, `Pedido`, `Movimento`):**
   - *Por quê:* embora todas já pertençam a uma `Loja` (que aponta para `Organizacao`), manter `organizacaoId` direto na tabela evita `JOIN`s obrigatórios com `Loja` em toda consulta multi-tenant e permite criar índices compostos iniciando por `organizacaoId`, acelerando leituras consolidadas de rede ("Todas as Lojas") e reforçando segurança de isolamento.
2. **Snapshots congelados em `ItemPedido`, `Pedido` e `Movimento`:**
   - `ItemPedido` congela `produtoNomeSnapshot`, `precoUnitario` e `subtotal`.
   - `Pedido` e `Movimento` congelam `vendedorRefId`, `vendedorNomeSnapshot`, `vendedorEmailSnapshot`, `vendedorMatriculaSnapshot`, `vendedorDataAdmissaoSnapshot` e `vendedorDataDesligamentoSnapshot`.
   - *Por quê:* dados contábeis representam fatos históricos no instante da transação. Se o preço de um produto subir amanhã ou o vendedor mudar de nome/e-mail ou for demitido, os pedidos antigos não podem mudar retroativamente.
3. **Tabela espelho `Movimento` junto com `Pedido`/`ItemPedido`:**
   - *Por quê:* `Pedido` + `ItemPedido` modelam o documento comercial (carrinho, pagamento, comprovante, cliente, status de cancelamento), enquanto `Movimento` atua como um **livro-razão (ledger) unificado** de entradas, saídas, ajustes unitários e estornos (`estorno = true`), simplificando auditoria de estoque e agregações analíticas.

## 3.3 Chaves, Constraints e Integridade Referencial

- **Chaves Primárias:** inteiros autoincrementais (`Int @id @default(autoincrement())`), compactos para índices B-Tree e usados na derivação determinística da matrícula (`MAT-00001`).
- **Constraints `UNIQUE` compostas (integridade multi-tenant no banco, não apenas no código):**
  - `Organizacao`: `slug @unique`
  - `Loja`: `@@unique([organizacaoId, slug])` (duas empresas diferentes podem ter filial `matriz`)
  - `Usuario`: `@@unique([organizacaoId, email])` (o mesmo e-mail pode atuar em duas organizações diferentes, mas nunca duplicado na mesma) e `matricula @unique`
  - `RegistroDesligamento`: `@@unique([organizacaoId, vendedorRefId])`
  - `Categoria`: `@@unique([lojaId, nome])` (unicidade por filial)
  - `Pedido`: `@@unique([organizacaoId, codigo])`
- **Tipos monetários exatos:** `Decimal @db.Decimal(10, 2)` em `Produto.preco`, `Pedido.valorTotal`, `ItemPedido.precoUnitario/subtotal`, `Movimento.precoUnitario/valorTotal`, evitando erros de arredondamento de ponto flutuante binário (`FLOAT`/`DOUBLE`).
- **Política híbrida de exclusão:**
  - **Soft Delete (`ativo: Boolean`)** para `Produto`, `Categoria`, `Fornecedor` e `Loja` com histórico — se o `ADMIN` acionar `DELETE` em item referenciado, o service converte em inativação lógica sem estourar erro `500` de FK (`P2003`).
  - **Hard Delete Auditável** para `Usuario` (`onDelete: SetNull` + `RegistroDesligamento` + snapshots), liberando o e-mail e limpando credenciais sem perder histórico.

## 3.4 Índices Existentes e Suas Justificativas

Todos os índices abaixo estão declarados diretamente em `backend/prisma/schema.prisma`:

- **`Usuario`**: `[organizacaoId, email]`, `[organizacaoId, role]`, `[organizacaoId, situacao]`, `[lojaId]`, `[matricula]` -> acelera login, validação de último `ADMIN ATIVO`, listagem filtrada de equipe e busca por matrícula.
- **`Produto`**: `[organizacaoId, lojaId, ativo]`, `[lojaId, categoriaId, quantidade]`, `[lojaId, fornecedorId]`, `[lojaId, quantidade]`, `[lojaId, nome]` -> suporta listagem paginada por loja/status, alertas de estoque baixo (`quantidade < 10`) e agregações por categoria/fornecedor.
- **`Pedido`**: `[organizacaoId, lojaId, createdAt]`, `[organizacaoId, vendedorRefId, createdAt]`, `[lojaId, status, tipo, createdAt]` -> acelera paginação cronológica, sigilo do `OPERADOR` (`vendedorRefId`) e filtragem de pedidos `CONCLUIDO` para faturamento.
- **`ItemPedido`**: `[pedidoId]`, `[produtoId]` -> acelera carregamento de itens de um pedido e verificação de vínculos históricos antes de exclusão.
- **`Movimento`**: `[organizacaoId, lojaId, data]`, `[organizacaoId, vendedorRefId, data]`, `[lojaId, produtoId, data]`, `[pedidoId]` -> sustenta o livro-razão paginado, histórico por produto, relatórios de desempenho por vendedor (`1m`/`6m`/`1y`) e reconciliação com pedidos.
- **`RegistroDesligamento`**: `[organizacaoId, dataDemissao]`, `[organizacaoId, matricula]` -> acelera listagem de desligados e reemissão de relatório por matrícula.

## 3.5 Transações, Concorrência, Paginação e N+1

- **Transações e Concorrência (Implementado):**
  - `prisma.$transaction` no onboarding (`Organizacao` + `Loja` + `ADMIN`), criação de usuário + matrícula, importação em lote (`commit`), criação de pedido multi-item, estorno de pedido, ajuste unitário e demissão.
  - Lock pessimista `SELECT ... FOR UPDATE` com `ORDER BY id ASC` em pedidos, estornos e ajustes unitários.
- **Paginação (Implementado com ressalva honesta):**
  - Paginação por offset (`skip`/`take`) com `Promise.all([findMany, count])` e teto de `100` registros por página em `/products`, `/orders`, `/movements` e `/users`.
  - **Ressalva real identificada no código:** `listOrdersPaginated`, `listMovementsPaginated` e `listProductsPaginated` ainda aceitam `limit="all"`, o que remove `take` (usado atualmente pelo gráfico mensal do dashboard e exportações — mapeado como ponto de melhoria `DESEMPENHO-01`/`DESEMPENHO-03`).
- **Prevenção de N+1 Queries (Implementado e Oportunidade Mapeada):**
  - **Resolvido:** rankings de vendedores (`/movements/performance`), estatísticas por usuário (`/movements/user-stats`), relatório de vendas e métricas por fornecedor (`/suppliers/stats`) foram reescritos em **SQL nativo agregado (`$queryRaw`)** no PostgreSQL, eliminando o gargalo de N+1 que chegava a `3.117,9 ms` na baseline de 08/11/2026.
  - **Oportunidade mapeada no código:** em `orderService.js` (`createOrder`), a gravação de `itemPedido`, atualização de `produto` e inserção de `movimento` ainda usa loops `for ... await` dentro da transação (adequado para carrinhos pequenos de varejo, mas otimizável com `createMany` ou `UPDATE ... FROM VALUES` caso carrinhos fiquem muito extensos).

## 3.6 Respostas Prontas para Perguntas de Banco de Dados

### 1. *"Por que escolheu PostgreSQL?"*
> *"O domínio do Estoque.OS é fortemente relacional e financeiro: organizações têm filiais, filiais têm produtos, pedidos possuem itens e movimentações que precisam manter integridade transacional estrita. O PostgreSQL me dá transações ACID maduras, suporte nativo a `NUMERIC/DECIMAL(10,2)` sem erro de ponto flutuante, travas por linha (`SELECT ... FOR UPDATE`), constraints compostas multi-tenant e SQL analítico rico para agregações com `$queryRaw`. Além disso, usar o Neon com pooler PgBouncer me deu PostgreSQL gerenciado com custo viável em nuvem."*

### 2. *"Por que estruturou as tabelas dessa maneira (Pedido + ItemPedido + Movimento + RegistroDesligamento)?"*
> *"Porque cada tabela responde a uma responsabilidade de negócio distinta. `Pedido` e `ItemPedido` representam o evento comercial com forma de pagamento, comprovante e itens congelados. `Movimento` funciona como um livro-razão unificado de todas as entradas, saídas, ajustes avulsos e estornos (`estorno = true`), facilitando auditoria e cálculos de giro. Já `RegistroDesligamento` e os snapshots de vendedor permitem excluir fisicamente a conta de um ex-funcionário sem perder histórico nem violar chaves estrangeiras."*

### 3. *"Como evita inconsistências nos dados?"*
> *"Em três camadas: primeiro no schema do banco, com tipos `Decimal(10, 2)`, constraints `UNIQUE` compostas por tenant/loja, chaves estrangeiras e Soft Delete automático para catálogo com histórico; segundo na camada transacional, agrupando todas as escritas relacionadas dentro de `prisma.$transaction` para garantir comportamento all-or-nothing; e terceiro nas consultas analíticas, filtrando explicitamente `estorno = false` e pedidos `CONCLUIDO` para que cancelamentos nunca inflem faturamento."*

### 4. *"Como impediria duas operações conflitantes simultaneamente?"*
> *"No fechamento e estorno de pedidos e nos ajustes de estoque, eu não confio em leitura seguida de escrita comum. Dentro da transação no PostgreSQL, travo as linhas dos produtos envolvidos com `SELECT ... FOR UPDATE` ordenadas por `id ASC` e só então valido saldo disponível e aplico o novo valor. A segunda transação concorrente fica enfileirada no banco esperando o commit da primeira e, ao adquirir o lock, já enxerga o saldo atualizado — se não houver mais estoque, recebe erro 400 limpo sem gerar saldo negativo. Para evitar cliques duplos do mesmo cliente, somo a isso `Idempotency-Key`."*

### 5. *"Como lidaria com milhões de registros?"*
> *"Hoje o projeto usa paginação por offset (`skip`/`take`) e ainda aceita `limit=all` em alguns endpoints, o que funciona bem para o volume atual de PMEs, mas degradaria com milhões de linhas. Para escalar para essa ordem de grandeza, eu aplicaria quatro evoluções: (1) remover `limit=all` criando endpoints agregados como `GET /movements/flow-summary`; (2) trocar paginação por offset por **cursor-based pagination (keyset pagination)** em `Movimento` e `Pedido`, usando `(createdAt, id)`; (3) adotar particionamento de tabela por data ou `organizacaoId` no PostgreSQL (ou *materialized views* para dashboards históricos); e (4) revisar buscas `ILIKE '%termo%'` migrando para índices GIN com `pg_trgm` ou Full-Text Search."*

### 6. *"O que faria para otimizar consultas lentas?"*
> *"Primeiro mediria antes de chutar: analisaria os logs estruturados do Pino (`durationMs` + `requestId`) para achar o endpoint lento e rodaria `EXPLAIN (ANALYZE, BUFFERS)` no PostgreSQL para ver se há Sequential Scan, sort em disco ou excesso de round-trips. Depois atacaria a causa raiz — como já fiz ao substituir consultas N+1 de ranking por `$queryRaw` agregado e ao criar índices compostos iniciando por `organizacaoId` e `lojaId`. Se a lentidão fosse de leitura repetitiva em dados pouco mutáveis, adicionaria cache (hoje em memória, ou Redis em cenário multi-instância), e se fosse de escrita em lote (como carrinhos muito grandes), substituiria inserts sequenciais no loop por `createMany`."*

---

# Parte 4 — Justificativa das Tecnologias e Decisões de Engenharia

## 4.1 Backend (O que está implementado e por quê)

- **Node.js (ES Modules):**
  - *Por que fez sentido:* o sistema é predominantemente **I/O-bound** (consultas ao PostgreSQL remoto no Neon, chamadas HTTPS ao Cloudinary, parsing de requisições JSON/multipart). O modelo non-blocking I/O com Event Loop do Node.js atende múltiplas requisições concorrentes sem alocar uma thread por conexão, além de compartilhar JavaScript entre frontend e backend, acelerando a entrega e padronizando utilitários de validação/formatação.
  - *Cuidado com o Event Loop:* operações potencialmente CPU-intensive no projeto são o hashing de senha com `bcryptjs` (custo 10, usado apenas em login/cadastro e protegido por `loginLimiter`/`registerLimiter`) e o parsing/geração de planilhas `ExcelJS` (limitado explicitamente a `2 MB` e `5.000` linhas para não travar o Event Loop).
- **Express 5 (`express@5.2.1`):**
  - *Por que foi escolhido:* maturidade, ecossistema direto (`helmet`, `cors`, `express-rate-limit`, `multer`), pipeline de middlewares extremamente legível e suporte nativo do Express 5 para propagação de erros em handlers `async`, reduzindo boilerplate no encaminhamento para o `errorHandler.js`.
  - **Express vs. Fastify (comparação honesta):** o projeto **não usa Fastify**. Fastify traz vantagens claras quando se busca maior throughput bruto de roteamento/serialização via `fast-json-stringify` e validação de schema JSON integrada (Ajv) desde o primeiro dia. No contexto do Estoque.OS, o principal gargalo de latência não era o overhead de parsing do Express (~sub-milissegundo), mas sim a **latência WAN até o PostgreSQL Neon (~140 ms por round-trip)**. Por isso, otimizar SQL, índices e cache de sessão trouxe muito mais ganho real do que trocar Express por Fastify. Em um serviço de altíssimo throughput com payloads JSON intensivos, Fastify seria um forte candidato.
- **Prisma ORM + `$queryRaw` híbrido:**
  - *Por que foi escolhido:* entrega produtividade, migrações declarativas versionadas (`9` migrations), tipagem de schema centralizada e proteção automática contra SQL Injection (inclusive nas template strings `Prisma.sql` / `$queryRaw`). Onde o ORM gera sobrecarga ou limita agregações complexas e locks (`FOR UPDATE`, rankings com snapshots), o projeto desce conscientemente para SQL nativo parametrizado.
- **Frontend — React 19 + Vite + Zustand + Tailwind:**
  - *Por que foram escolhidos:* Vite oferece build rápido e DX excelente; **Zustand** resolve estado global (autenticação, usuário, tema e `selectedLojaId` do multi-tenant) com uma fração do boilerplate de Redux e sem causar re-renders em cascata como contextos gigantes; Tailwind agiliza consistência visual (incluindo Dark/Light mode).

## 4.2 Cache e Desempenho (O que existe vs. Quando usar Redis)

- **O que ESTÁ implementado hoje:**
  - **Cache em memória (`Map`) com TTL e invalidação ativa:**
    - `userCache` (`authMiddleware.js`, TTL `60s`, limpeza a cada `30s`): evita consultar `Usuario + Organizacao + Loja` no Neon a cada requisição autenticada, economizando cerca de **~140 ms de latência WAN** em cache hit.
    - `namesCacheByScope` (TTL `30s`): acelera listagens auxiliares de nomes por escopo.
    - **Invalidação ativa em escrita:** toda alteração de usuário, suspensão, férias, transferência, demissão ou inativação de loja chama `invalidateUserCache(...)` imediatamente, impedindo que um usuário bloqueado continue operando durante os 60s de TTL.
  - **Idempotência e Rate Limit em memória:** `orderIdempotencyStore` (10 min), `idempotencyStore` (10 min), `recentOperations` (debounce curto) e `express-rate-limit` (armazenamento padrão em memória).
- **O que NÃO está implementado hoje: Redis.**
  - *Por que não foi usado agora:* o backend roda hoje em **instância única** no Render. Subir e manter um servidor Redis adicional acrescentaria custo, mais um ponto de rede (mais uma chamada WAN por requisição) e complexidade operacional sem ganho real em instância única.
  - *Quando Redis passaria a ser obrigatório:* no momento em que o backend escalar horizontalmente para **2 ou mais instâncias atrás de um Load Balancer**. Com múltiplas réplicas, um `Map` em memória fica isolado por processo: invalidar o `userCache` na Instância A não invalidaria na Instância B; o `Idempotency-Key` de um retry que cair em outra réplica falharia; e o rate limit ficaria dividido entre instâncias. Nesse cenário, Redis entraria para centralizar **cache de sessão com invalidação compartilhada, chaves de idempotência distribuídas (`SET NX EX`) e store do rate limiter**.

## 4.3 Processamento Assíncrono (O que existe vs. Filas/Workers)

- **O que ESTÁ implementado hoje:** processamento assíncrono no Event Loop do Node.js dentro do ciclo HTTP, sem broker de mensageria (sem RabbitMQ, Kafka ou BullMQ).
- **Por que essa escolha é coerente hoje:** o usuário do balcão precisa de resposta imediata no fechamento do pedido (saber na hora se houve estoque e imprimir o recibo), e as importações são limitadas a `5.000` linhas (`2 MB`) em um fluxo síncrono com `preview` + `commit`.
- **Quando faria sentido extrair Workers / Filas (e RabbitMQ vs. Kafka):**
  - *Operações candidatas a sair do ciclo HTTP no futuro:* upload/redimensionamento de imagens pesadas (ou upload direto frontend -> Cloudinary com assinatura), importações acima de 50 mil linhas, emissão assíncrona de notas fiscais (NFC-e/NF-e com SEFAZ instável), envio de e-mails transacionais e geração de relatórios massivos.
  - **RabbitMQ / BullMQ (Redis):** ideal para **filas de tarefas (work queues)** com *acknowledgment*, *retry com backoff exponencial*, *Dead Letter Queues (DLQ)* para falhas permanentes e **idempotência** no consumidor (usando chave única de operação no banco para garantir efeito *at-least-once* seguro). Seria a escolha natural primeiro para o Estoque.OS.
  - **Kafka:** faria sentido apenas em escala muito maior, se o sistema evoluísse para uma arquitetura orientada a eventos com múltiplos consumidores independentes precisando reprocessar streams históricos de alto volume (ex.: analytics em tempo real, motor antifraude, data lake e ERP distribuído lendo o mesmo log de eventos de venda). Colocar Kafka hoje seria *over-engineering* puro.

## 4.4 Arquitetura: Monólito Modular vs. Microsserviços

- **Decisão atual:** **Monólito Modular** (módulos bem isolados por domínio: `auth`, `stores`, `users`, `products`, `categories`, `suppliers`, `orders`, `movements`).
- **Por que NÃO usar Microsserviços aqui:**
  - Todas as entidades participam de transações ACID compartilhadas (ex.: `POST /orders` valida `Loja`, `Fornecedor`, trava `Produto`, cria `Pedido`, `ItemPedido` e `Movimento` na mesma transação). Quebrar isso em microsserviços exigiria transações distribuídas (Saga Pattern, Outbox Pattern, consistência eventual), adicionando latência de rede, complexidade de deploy, Service Discovery e monitoramento distribuído sem que haja múltiplos times independentes ou gargalos isolados que justifiquem o custo.
  - *Quando faria sentido extrair um serviço:* apenas se um módulo específico tivesse perfil de carga ou dependência radicalmente diferente (por exemplo, um serviço dedicado de emissão fiscal NFC-e/SEFAZ ou um worker pesado de processamento de planilhas/BI).

## 4.5 Infraestrutura e Confiabilidade

- **O que ESTÁ implementado hoje:**
  - Deploy cloud separado: **Vercel** (frontend SPA estático/CDN), **Render** (API Node.js), **NeonDB** (PostgreSQL gerenciado com pooler PgBouncer) e **Cloudinary** (CDN de mídia).
  - **Health checks:** `GET /` (liveness simples) e `GET /test-db` (readiness/conectividade com `SELECT NOW()` sem vazar detalhes internos em produção).
  - **Observabilidade:** logs estruturados JSON com `Pino` (`logger.js`) + `Correlation ID` (`X-Request-Id` em `requestLogger.js`) medindo `durationMs` e associando usuário autenticado.
  - **Graceful Shutdown:** listeners de `SIGTERM` e `SIGINT` fechando novas conexões HTTP, aguardando conclusão das em andamento, desconectando Prisma (`prisma.$disconnect()`) e com timer de contingência de 10s (`.unref()`).
- **O que NÃO está implementado hoje (melhorias futuras mapeadas):**
  - Containerização com `Dockerfile`/`docker-compose` para paridade total local-produção.
  - Pipeline automatizado de **CI/CD** (ex.: GitHub Actions rodando ESLint, testes E2E contra banco efêmero e deploy condicionado).
  - Stack externa de métricas/alertas (Prometheus/Grafana, Sentry ou OpenTelemetry) e múltiplas réplicas com Load Balancer e Failover multi-região.

---

# Parte 5 — Respostas Prontas para Entrevistas

Use os modelos abaixo como base de argumentação — adapte com suas palavras para soar natural:

### 1. Sobre Segurança e Multi-Tenancy
> *"Uma das preocupações durante a implementação foi garantir que o isolamento multi-tenant não dependesse da boa-fé do frontend. Por isso, todo endpoint passa pelo `tenantScope.js`: se o usuário é `GERENTE` ou `OPERADOR`, qualquer `X-Loja-Id` enviado na requisição é ignorado e o servidor trava a consulta na filial vinculada à sessão dele. E quando um `ADMIN` tenta acessar uma loja que não pertence à organização dele, respondemos `404` em vez de `403`, evitando até revelar que aquele ID existe em outro cliente."*

### 2. Sobre Concorrência em Estoque
> *"Para evitar inconsistência de saldo em vendas simultâneas, toda baixa e estorno de estoque roda dentro de uma transação no PostgreSQL usando `SELECT ... FOR UPDATE`. Em pedidos multi-item, eu ainda ordeno os IDs dos produtos em ordem crescente antes de adquirir o lock. Essa decisão evita deadlocks circulares entre dois carrinhos que contenham os mesmos itens em ordens diferentes."*

### 3. Sobre Performance e Otimização Real
> *"Durante os testes de auditoria, percebi dois gargalos claros: consultas N+1 nos rankings de vendedores — que chegaram a passar de 3 segundos sob concorrência — e a latência de rede entre o Render e o NeonDB, em torno de 140 ms por ida ao banco. Resolvi o primeiro reescrevendo as agregações em SQL nativo com `$queryRaw` e índices compostos por tenant; e reduzi o segundo criando um `userCache` em memória com TTL de 60 segundos, mas com invalidação imediata sempre que um colaborador é suspenso, transferido ou demitido."*

### 4. Sobre Integridade Financeira e Demissão de Funcionários
> *"Do ponto de vista de modelagem, o maior cuidado foi não deixar alterações cadastrais reescreverem o passado. Preços são armazenados em `Decimal(10, 2)` e congelados em `ItemPedido` no momento da venda. Da mesma forma, quando um colaborador é demitido, eu excluo fisicamente a conta de `Usuario` — liberando o e-mail e removendo o avatar — enquanto `ON DELETE SET NULL` preserva os pedidos com snapshots imutáveis do vendedor e uma tabela `RegistroDesligamento` mantém o histórico completo para reemissão do relatório mensal."*

### 5. Sobre Observabilidade e Produção
> *"Mesmo sendo um projeto de portfólio, eu quis incorporar práticas de produção. Coloquei logs estruturados em JSON com Pino carregando um `X-Request-Id` único por requisição, configurei `trust proxy` para o rate limiting enxergar o IP real atrás do Render, suprimi detalhes de banco em erros 500 não operacionais e implementei Graceful Shutdown para fechar o servidor HTTP e o Prisma de forma limpa durante reinicializações."*

---

# Parte 6 — Gargalos, Limitações Reais e Plano de Evolução

> **Por que esta seção é ouro na entrevista:** nenhum sistema real é perfeito. Saber apontar limitações concretas do próprio código — explicando o contexto da decisão e o caminho de evolução — diferencia um desenvolvedor júnior de um engenheiro maduro.

## 6.1 Problemas Efetivamente Identificados no Código Atual

1. **Atraso fixo de `1000 ms` em `apiClient.js` (Frontend):**
   - *Onde está:* `frontend/src/services/api/apiClient.js` (`executeRequest` executa `await delay(1000)` **antes** de chamar `fetchCallback()`).
   - *Contexto:* foi criado para exibir o aviso de cold-start do plano gratuito do Render, mas na prática adiciona 1 segundo artificial a toda requisição mesmo quando o servidor já está acordado.
   - *Evolução direta:* disparar o `fetch` imediatamente e usar um `setTimeout(..., 1000)` apenas para exibir o toast se a resposta ainda não tiver chegado (cancelando o timer no `finally`).
2. **Permissão de `limit="all"` em listagens paginadas (`DESEMPENHO-01` / `DESEMPENHO-03`):**
   - *Onde está:* `orderService.js`, `movementService.js` e `productService.js` removem o teto de `100` registros quando `limit === "all"`.
   - *Impacto:* com crescimento de histórico, uma chamada `limit=all` (como a usada para alimentar gráfico mensal) puxa milhares de registros para a memória do Node e do navegador.
   - *Evolução direta:* criar endpoint agregado `GET /movements/flow-summary` usando `DATE_TRUNC` + `SUM` no PostgreSQL e remover a opção `limit=all` das rotas paginadas.
3. **Bundle único de ~1 MB no Frontend (`DESEMPENHO-08`):**
   - *Onde está:* build do Vite gera `1.020,48 kB` JS (`284,61 kB` gzip) em chunk principal único, carregando bibliotecas pesadas como `Recharts` e `Framer Motion` mesmo em telas simples.
   - *Evolução direta:* aplicar *code splitting* por rota com `React.lazy()` + `<Suspense>` e `manualChunks` no Vite.
4. **Chamadas `fetch()` residuais fora do `apiClient.js` (`TELA-02`):**
   - *Onde está:* 2 chamadas diretas em `EditarItem.jsx` que não herdam automaticamente toda a padronização centralizada.
   - *Evolução direta:* migrar ambas para os módulos `products.api.js` / `apiClient.js`.
5. **Inserções/updates sequenciais em loop dentro da transação de `createOrder`:**
   - *Onde está:* `orderService.js` (linhas 329–358) usa `for ... await` para criar cada `ItemPedido`, atualizar cada `Produto` e criar cada `Movimento`.
   - *Impacto:* para carrinhos típicos de 1 a 10 itens o impacto é baixo, mas em carrinhos com 50+ itens aumenta o número de round-trips dentro da transação (segurando o lock `FOR UPDATE` por mais tempo).
   - *Evolução direta:* usar `createMany` para `ItemPedido` e `Movimento` e um `UPDATE` em lote (`UPDATE "Produto" ... FROM (VALUES ...)`) para reduzir o tempo de retenção do lock.
6. **JWT armazenado em `localStorage` (`ACESSO-04`):**
   - *Contexto:* adotado pela simplicidade de comunicação cross-domain entre frontend na Vercel e API no Render.
   - *Trade-off:* em caso de vulnerabilidade XSS na SPA, um script malicioso conseguiria ler o token (risco hoje mitigado por React + `escapeHtml` nos PDFs, mas ainda inferior a cookies `HttpOnly`).
   - *Evolução direta:* sob domínio unificado (ex.: `app.dominio.com` e `api.dominio.com`), migrar para cookies `HttpOnly`, `Secure`, `SameSite=Lax/Strict` com *Access Token* curto + *Refresh Token* com rotação.

## 6.2 Riscos Que Podem Aparecer Dependendo da Escala

1. **Escala Horizontal (2+ instâncias de backend) com estado em memória (`OPERACAO-06`):**
   - `userCache`, `namesCacheByScope`, `orderIdempotencyStore`, `idempotencyStore`, `recentOperations` e `express-rate-limit` vivem na memória RAM do processo Node. Em múltiplas instâncias, perdem consistência entre réplicas.
   - *Evolução:* externalizar esses estados para **Redis**.
2. **Upload síncrono passando pelo disco do servidor (`DESEMPENHO-07`):**
   - Hoje o arquivo passa por `Frontend -> Multer (disco local do Render) -> Cloudinary -> fs.unlink`. Sob alto volume de uploads simultâneos, consome largura de banda, memória/disco e sockets da API.
   - *Evolução:* adotar *Direct-to-Cloudinary Signed Uploads* (o backend apenas assina uma permissão curta já com a pasta do tenant e o frontend envia o binário direto para a CDN).
3. **Paginação por Offset e buscas `contains` (`ILIKE`) em milhões de registros:**
   - `OFFSET` alto obriga o PostgreSQL a descartar muitas linhas; `contains` com `%termo%` não usa índice B-Tree padrão.
   - *Evolução:* Keyset Pagination + índices `GIN`/`pg_trgm`.
4. **Cold-Start e Ponto Único de Falha em Hospedagem Gratuita/Single-Instance:**
   - O backend em instância única no Render hiberna por inatividade e não possui failover automático multi-instância.
   - *Evolução:* instância sempre ativa com réplicas atrás de Load Balancer e monitoramento externo com alertas.

## 6.3 Melhorias Futuras Interessantes (Não Necessárias Agora)

- **Validação de tamanho de string no banco (`ENTRADA-01`):** adicionar `@db.VarChar(...)` no `schema.prisma` para impor limites físicos além das validações de aplicação.
- **CI/CD e Qualidade Contínua (`QUALIDADE-01`):** pipeline no GitHub Actions rodando lint, testes E2E de API e testes de browser com Playwright, além de novo benchmark HTTP pós-otimizações.
- **Dockerização:** `Dockerfile` multi-stage e `docker-compose.yml` com PostgreSQL local para onboarding imediato de outros devs.
- **Evolução de produto SaaS:** integração fiscal (NFC-e / NF-e), billing recorrente (Stripe / Asaas) e leitura de código de barras (SKU/EAN).

## 6.4 Como Responder Quando o Entrevistador Apontar uma Limitação

Use sempre a fórmula em 4 passos (**Reconhecer -> Contextualizar -> Mostrar alternativas -> Caminho de evolução**):
> *"Sim, você pegou um ponto real. Hoje o cache de sessão e a idempotência estão em memória porque a aplicação roda em instância única no Render — colocar Redis agora adicionaria custo e latência extra de rede sem necessidade imediata. Porém, eu já mapeei isso como pré-requisito arquitetural: antes de subir uma segunda réplica atrás de um Load Balancer, a primeira migração seria mover `userCache`, chaves de idempotência e o store do `express-rate-limit` para Redis, garantindo invalidação e contagem consistentes entre todas as instâncias."*

---

# Parte 7 — Preparação para Perguntas Difíceis (Enrascadas)

### Pergunta 1: *"Por que você não utilizou Redis nesse projeto?"*
1. **O que o entrevistador avalia:** se você escolhe tecnologia por hype ou por análise de trade-off, custo operacional e arquitetura real.
2. **Resposta técnica recomendada:**
   *"Porque o backend hoje opera em instância única. Em instância única, um `Map` em memória com TTL e limpeza periódica resolve o gargalo real — cortar ~140 ms de latência WAN até o Neon por requisição autenticada — sem adicionar mais um salto de rede nem custo de infraestrutura. O ponto crítico que eu garanti foi a invalidação ativa em toda escrita de usuário ou loja para não deixar sessão revogada ativa. Se o sistema precisar escalar horizontalmente para 2+ instâncias, aí sim o Redis deixa de ser opcional e passa a ser necessário para compartilhar cache, idempotência e rate limit."*
3. **O que evitar responder:** *"Não tive tempo"*, *"Ainda não aprendi Redis"* ou *"Cache em memória é sempre melhor que Redis"*.
4. **Possível aprofundamento:** *"E se você colocar Redis depois, como lidaria com cache stampede ou queda do próprio Redis?"* (Dica: mencionar *fallback* seguro para o banco em erro de leitura do Redis e *jitter* no TTL / single-flight).

---

### Pergunta 2: *"Por que usou Express em vez de Fastify? Qual seria o problema de usar só Express?"*
1. **O que o entrevistador avalia:** domínio real sobre frameworks Node.js e capacidade de identificar onde está o verdadeiro gargalo de performance.
2. **Resposta técnica recomendada:**
   *"Escolhi Express 5 pela simplicidade do pipeline de middlewares, ecossistema direto para Helmet, Multer e Rate Limit, e pelo suporte nativo a erros async no Express 5. O 'problema' do Express em comparação ao Fastify é que ele tem menor throughput puro de roteamento/serialização JSON e não traz validação de schema compilada por padrão. Só que no meu cenário, o tempo de CPU no Express era irrelevante perto dos ~140 ms de latência de rede até o PostgreSQL em nuvem. Então investi esforço onde havia ganho real: eliminar N+1 com SQL nativo, índices compostos e cache de sessão. Se eu estivesse construindo um API Gateway ou microserviço de altíssimo RPS focado em JSON pesado, Fastify seria minha primeira opção."*
3. **O que evitar responder:** *"Express é o que todo mundo usa"* ou *"Express é tão rápido quanto Fastify em qualquer cenário"*.
4. **Possível aprofundamento:** *"Como você estruturaria validação de payload e contrato de API de forma mais rigorosa hoje?"* (Dica: citar Zod/Joi ou OpenAPI/JSON Schema).

---

### Pergunta 3: *"Por que você fez um monólito em vez de microsserviços?"*
1. **O que o entrevistador avalia:** maturidade arquitetural (evitar *over-engineering* e entender custos de sistemas distribuídos).
2. **Resposta técnica recomendada:**
   *"Porque o domínio do Estoque.OS exige consistência transacional forte entre entidades altamente relacionadas — um pedido multi-item precisa travar `Produto`, criar `Pedido`, `ItemPedido` e `Movimento` na mesma transação ACID. Dividir isso em microsserviços para um time pequeno traria transações distribuídas, Saga/Outbox, latência entre serviços e complexidade operacional sem benefício proporcional. Optei por um monólito modular bem separado por domínio, o que me dá simplicidade agora e facilita extrair no futuro apenas o que tiver perfil de carga diferente, como um serviço fiscal ou de processamento pesado de planilhas."*
3. **O que evitar responder:** *"Microsserviços são muito difíceis"* ou *"Microsserviços nunca valem a pena"*.
4. **Possível aprofundamento:** *"Se você tivesse que extrair um único módulo hoje para um serviço separado, qual escolheria e como garantiria consistência?"* (Dica: extrair emissão fiscal ou processamento de planilhas gigantes via fila + Outbox Pattern).

---

### Pergunta 4: *"Como você garante que uma venda ou operação não seja processada duas vezes?"*
1. **O que o entrevistador avalia:** entendimento de idempotência, concorrência e falhas de rede.
2. **Resposta técnica recomendada:**
   *"Em `POST /orders` e `POST /products/:id/adjust`, uso `Idempotency-Key` com escopo por organização e loja (`orgId:lojaId:key`, TTL de 10 minutos). Antes de abrir a transação, marco a chave como `PROCESSING`; se uma segunda requisição idêntica chegar simultaneamente, ela recebe `409 Conflict`. Se chegar após a conclusão (`DONE`), devolvo o pedido original já salvo sem executar novo débito de estoque. Se a transação falhar com erro, removo a chave no `catch` para permitir nova tentativa legítima. Hoje esse mapa está em memória (adequado à instância única); em produção multi-instância ou com filas, eu persistiria a chave em tabela com constraint `UNIQUE` no PostgreSQL ou no Redis com `SET NX EX`."*
3. **O que evitar responder:** *"Eu desabilito o botão no frontend"* (isso é UX, nunca garantia de backend!).
4. **Possível aprofundamento:** *"E se o servidor cair exatamente depois do commit no PostgreSQL e antes de responder ao cliente?"* (Dica: explicar por que persistir a `Idempotency-Key` dentro da própria transação no PostgreSQL — ou Outbox — fecha essa janela de falha).

---

### Pergunta 5: *"O que aconteceria se o banco de dados ficasse indisponível?"*
1. **O que o entrevistador avalia:** resiliência, degradação controlada e comportamento real do código sob falha de dependência.
2. **Resposta técnica recomendada:**
   *"Como o sistema é transacional e depende do PostgreSQL para quase toda leitura e escrita, uma indisponibilidade do Neon derrubaria novas operações. O que o código já garante hoje nesse cenário: (1) o `errorHandler.js` captura o erro de banco como erro 500 não-operacional, registra o stack trace completo no Pino com `requestId` e devolve uma mensagem genérica segura ao cliente sem vazar strings de conexão ou SQL; (2) a rota `/test-db` detecta a falha para monitoramento sem vazar `details` em produção; e (3) requisições autenticadas em cache hit no `authMiddleware` não falham na camada de auth, mas falham de forma controlada na camada de service. O que eu **não** tenho hoje e adicionaria para maior resiliência: retry com backoff exponencial para falhas transitórias de conexão, circuit breaker e réplica de leitura/failover multi-região."*
3. **O que evitar responder:** *"O sistema continuaria funcionando normalmente pelo cache"* (falso — cache de sessão não substitui o banco de dados).
4. **Possível aprofundamento:** *"Como o Neon/PgBouncer se comporta quando há pico de conexões e como o Prisma lida com connection pool?"*

---

### Pergunta 6: *"Como seu sistema se comportaria com 10 mil requisições simultâneas?"*
1. **O que o entrevistador avalia:** honestidade (não inventar benchmarks!), compreensão de gargalos de rede, Event Loop, banco e rate limit.
2. **Resposta técnica recomendada:**
   *"Sendo direto e honesto: com a infraestrutura atual (instância única no Render + Neon tier padrão + rate limit global de 400 req/15min/IP), ele **não suportaria** 10 mil requisições simultâneas — e eu não fiz teste de carga nessa escala. Os primeiros gargalos a estourar seriam: (1) o pool de conexões e contenção de locks `FOR UPDATE` no PostgreSQL caso muitas requisições disputem o mesmo produto; (2) CPU e memória do processo Node único (inclusive se houver chamadas `limit=all`, `bcrypt` ou `ExcelJS`); e (3) o próprio rate limiter barrando tráfego por IP. Para suportar 10k req/s de verdade, eu precisaria de escala horizontal atrás de Load Balancer, Redis para cache/sessão/idempotência/rate-limit distribuído, remoção de `limit=all`, réplicas de leitura para consultas analíticas, uploads diretos para CDN e testes de carga reais (k6/Artillery) para dimensionar pool e locks."*
3. **O que evitar responder:** *"Como usa Node.js que é assíncrono, ele aguenta tranquilo"* (erro grave de ingenuidade).
4. **Possível aprofundamento:** *"Em um flash sale onde 5 mil pessoas tentam comprar o mesmo SKU simultaneamente, o `SELECT ... FOR UPDATE` viraria gargalo. Como você redesenharia isso?"* (Dica: fila de reserva por SKU, decremento atômico `UPDATE ... WHERE quantidade >= qtd`, ou reserva prévia em Redis com reconciliação assíncrona).

---

### Pergunta 7: *"Qual é o maior gargalo da sua arquitetura atualmente?"*
1. **O que o entrevistador avalia:** visão crítica baseada em fatos do próprio código.
2. **Resposta técnica recomendada:**
   *"Hoje eu apontaria três gargalos concretos em camadas diferentes. Na experiência percebida pelo usuário, o `apiClient.js` do frontend ainda tem um `delay(1000)` fixo antes de cada chamada pensando no cold-start do Render — fácil de corrigir trocando por um timer só para o toast. No banco/API, ainda existe `limit=all` em listagens usadas por gráficos, que deve virar um endpoint SQL agregado (`flow-summary`), além dos loops `for ... await` dentro da transação de `createOrder`. E pensando em escala horizontal, o gargalo estrutural é ter cache, idempotência e rate limit em memória local — o que trava a aplicação em instância única até migrarmos esses estados para Redis."*
3. **O que evitar responder:** *"Não tem nenhum gargalo, já otimizei tudo"* ou apontar defeitos genéricos sem saber onde estão no código.
4. **Possível aprofundamento:** *"Se você tivesse apenas uma sprint de 1 semana para atacar performance, o que priorizaria primeiro e por quê?"* (Dica: 1º remover o `delay(1000)` fixo — ganho imediato de 1s em 100% das telas; 2º substituir `limit=all` por endpoint agregado; 3º code-splitting no Vite + medir com benchmark HTTP antes e depois).

---

### Pergunta 8: *"Seu `createOrder` faz `bcrypt` ou `ExcelJS` bloquearem o Event Loop do Node.js?"*
1. **O que o entrevistador avalia:** entendimento profundo de como funciona o Event Loop do Node.js (single-threaded para JS vs. libuv thread pool).
2. **Resposta técnica recomendada:**
   *"`createOrder` em si é praticamente todo I/O assíncrono (queries ao PostgreSQL via rede), então não bloqueia o Event Loop. Os dois pontos que realmente consomem CPU no projeto são o `bcryptjs` no login/cadastro e o `ExcelJS` na importação/exportação de planilhas. No caso do `bcryptjs`, diferente do `bcrypt` nativo em C++ que delega para o thread pool do libuv, a implementação em JS puro executa na thread principal (fatiada em ticks assíncronos); por isso limitei o custo em 10 e protegi as rotas `/auth/login` e `/auth/register` com rate limiters rígidos (`25/15min` e `15/1h`). Já no `ExcelJS`, impus teto explícito de `2 MB` e `5.000` linhas para evitar travar o Event Loop e estourar memória. Se planilhas crescessem muito, moveria esse processamento para `worker_threads` ou para uma fila com worker separado."*
3. **O que evitar responder:** *"Node.js é assíncrono, então nada bloqueia o Event Loop."*
4. **Possível aprofundamento:** *"Qual a diferença prática entre `worker_threads` e um serviço worker separado com fila?"*

---

### Pergunta 9: *"Guardar o JWT no `localStorage` não é uma falha de segurança? Por que fez assim?"*
1. **O que o entrevistador avalia:** domínio de AppSec em SPAs e consciência de trade-offs.
2. **Resposta técnica recomendada:**
   *"É um trade-off conhecido. Guardar JWT em `localStorage` deixa o token acessível ao JavaScript da página caso exista alguma vulnerabilidade de XSS. Eu adotei essa abordagem inicialmente porque o frontend roda na Vercel e o backend no Render em domínios diferentes, onde cookies cross-site (`SameSite=None`) sofrem restrições crescentes de navegadores modernos. Para mitigar o risco hoje, o React escapa interpolações por padrão, eu sanitizei todos os 4 geradores HTML/PDF com `escapeHtml`, bloqueei protocolos `javascript:`/`data:` nas URLs e defini expiração de 8h no JWT com validação em `HS256`. O próximo passo natural em um domínio customizado unificado é migrar para cookies `HttpOnly` + `Secure` + `SameSite=Lax` com `Refresh Token`."*
3. **O que evitar responder:** *"Sempre fiz com localStorage e nunca deu problema."*
4. **Possível aprofundamento:** *"Se você migrar para cookies `HttpOnly`, qual nova classe de vulnerabilidade passa a precisar de atenção?"* (Resposta esperada: **CSRF**, mitigada com `SameSite` + validação de `Origin`/token CSRF).

---

### Pergunta 10: *"No seu fluxo de upload para o Cloudinary, e se a API do Cloudinary ficar lenta ou fora do ar?"*
1. **O que o entrevistador avalia:** tratamento de integrações externas, gestão de recursos (sockets, disco) e falhas parciais.
2. **Resposta técnica recomendada:**
   *"Eu protegi a integração em `cloudinaryConfig.js` com `Promise.race` impondo um timeout rígido de 10 segundos, para que uma lentidão externa não deixe sockets HTTP pendurados indefinidamente. Além disso, o bloco `finally` sempre executa `fs.unlink` no arquivo temporário criado pelo Multer, garantindo que falhas de upload não encham o disco local do servidor. Em caso de falha, o erro sobe para o `errorHandler` sem gravar um produto ou comprovante quebrado no banco. Como evolução futura, o ideal para escala seria upload direto do frontend ao Cloudinary com assinatura gerada pelo backend, tirando o tráfego binário da API."*
3. **O que evitar responder:** *"O SDK do Cloudinary já resolve tudo sozinho."*
4. **Possível aprofundamento:** *"E se o upload para o Cloudinary der certo, mas a transação seguinte no PostgreSQL falhar? Fica imagem órfã?"* (Dica: reconhecer a janela de mídia órfã e citar compensação no `catch` com `deleteFromCloudinary` ou job periódico de reconciliação).

---

# Parte 8 — Roteiro para Simulação de Entrevista

Este arquivo é o seu material de estudo e referência rápida. Quando quiser **praticar ao vivo** a simulação interativa prevista na etapa 10 do prompt (uma pergunta por vez, sem facilitar, com avaliação de domínio técnico, correção de imprecisões, reescrita profissional da sua resposta e perguntas de aprofundamento), basta abrir o chat e enviar:

> **"Quero iniciar a simulação de entrevista técnica sobre o Estoque.OS baseada em `entrevista/DEFESA_TECNICA_ESTOQUE_OS.md`. Faça a primeira pergunta."**

### Sugestão de Roteiro de Estudo em 30 Minutos Antes da Entrevista
1. **Minutos 0–5:** ler em voz alta o pitch de apresentação (Seção 1.1) e o resumo arquitetural de 1–2 minutos (Seção 2.4).
2. **Minutos 5–15:** revisar os 5 fluxos com setas da Parte 2 (especialmente `POST /orders`, `POST /orders/:id/cancel` e `DELETE /users/:id`).
3. **Minutos 15–22:** revisar a Parte 3 (modelagem, `Decimal(10,2)`, `FOR UPDATE` ordenado, snapshots e respostas de banco).
4. **Minutos 22–30:** treinar as respostas da Parte 6 (limitações reais sem gaguejar) e Parte 7 (Redis, Fastify, Monólito vs. Microsserviços, 10k req/s, Event Loop e `localStorage`).
