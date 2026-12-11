# 01 — Apresentação do Projeto e Diferenciais Técnicos

> **Objetivo desta etapa:** Vender tecnicamente o **Estoque.OS** com naturalidade, clareza e confiança, demonstrando que cada peça da arquitetura e da modelagem existe para resolver um problema real de negócio ou de engenharia.

---

## 1. Respondendo: *"Conte um pouco sobre um projeto seu e explique como ele funciona."*

### Versão Elevator Pitch (45 segundos — ideal para triagem ou abertura rápida)

> "Um dos projetos mais completos que desenvolvi recentemente é o **Estoque.OS**, um SaaS B2B full-stack de gestão de estoque, pedidos multi-item e equipes pensado para redes varejistas e comércios que operam com uma ou múltiplas filiais.
>
> O problema real que eu quis resolver foi tirar pequenas e médias redes de planilhas soltas e sistemas frágeis que não isolam filiais, sofrem com furos de estoque sob vendas simultâneas e perdem histórico financeiro quando um preço muda ou um vendedor é demitido.
>
> Estruturei a aplicação com frontend em React 19, Vite e Zustand, e backend em Node.js com Express 5, Prisma ORM e PostgreSQL no Neon, em uma hierarquia **Organização -> Múltiplas Lojas**. Os destaques de engenharia ficam no isolamento multi-tenant centralizado no servidor com RBAC em 3 papéis, fechamento e estorno de pedidos com lock pessimista `SELECT ... FOR UPDATE` ordenado para evitar race conditions e deadlocks, idempotência contra clique duplo, agregações SQL nativas para eliminar N+1 e um modelo de demissão física auditável que preserva 100% do histórico contábil via snapshots."

---

### Versão Completa de Entrevista (2 a 3 minutos — tom natural e conversacional)

> "Eu desenvolvi o **Estoque.OS**, uma aplicação web full-stack no modelo SaaS B2B para controle de estoque, vendas multi-item, livro-razão de movimentações e gestão de equipes para empresas com uma ou várias filiais.
>
> Do ponto de vista de negócio, o sistema resolve quatro dores bem comuns no varejo: primeiro, permite migrar rapidamente de planilhas importando e exportando até 5.000 produtos em `.xlsx`/`.csv` com pré-validação em tela; segundo, organiza a operação na hierarquia **Organização (Rede) -> Múltiplas Lojas (Filiais)** com portais separados de login — um corporativo para `ADMIN` e outro operacional para `GERENTE` e `OPERADOR`; terceiro, garante que o operador de balcão veja apenas as próprias vendas enquanto o gerente administra sua unidade e o administrador alterna entre a rede consolidada ou qualquer filial; e quarto, entrega rastreabilidade financeira completa com comprovantes de pagamento, estornos supervisionados e 4 geradores de relatórios em PDF A4.
>
> Do ponto de vista técnico, construí um **monólito modular REST** em Node.js com Express 5 e Prisma conectado a um PostgreSQL gerenciado no Neon, com mídias isoladas por organização e loja no Cloudinary e SPA em React 19 com Zustand na Vercel.
>
> Quatro decisões de engenharia merecem destaque nesse projeto. A primeira é a **integridade de estoque sob concorrência**: quando um pedido multi-item é criado ou estornado, tudo roda numa transação ACID com `SELECT ... FOR UPDATE` ordenando os IDs dos produtos em ordem crescente para evitar tanto furos de estoque quanto deadlocks circulares, somado a suporte a `Idempotency-Key` contra clique duplo e timeouts.
>
> A segunda é a **integridade histórica e financeira**: todos os valores monetários usam `Decimal(10, 2)` com preços congelados em `ItemPedido` no momento da venda. E na gestão de RH, quando um colaborador é demitido, eu excluo fisicamente a conta em `Usuario` e o avatar — liberando credenciais e e-mail — mas preservo 100% do histórico contábil com `ON DELETE SET NULL`, snapshots imutáveis nos pedidos/movimentos e uma tabela dedicada `RegistroDesligamento`, permitindo reemitir o relatório mensal de desligamento a qualquer momento.
>
> A terceira foi **performance orientada a evidência**: durante uma auditoria no projeto em nuvem, identifiquei gargalos de N+1 nos rankings de vendedores — que passavam de 3 segundos sob concorrência — e latência WAN de ~140 ms por chamada até o Neon. Resolvi reescrevendo rankings e estatísticas em SQL nativo (`$queryRaw`) com índices compostos multi-tenant, e criando um cache em memória para autenticação (`userCache`, TTL 60s) com invalidação imediata sempre que um colaborador é suspenso, transferido, demitido ou tem a loja inativada.
>
> E a quarta foi **segurança e confiabilidade operacional**: JWT validado exclusivamente em `HS256` com fail-fast de segredo em produção, rate limiting em três níveis atrás de proxy (`trust proxy`), proteção contra XSS nos 4 geradores de PDF, Formula Injection nas planilhas, Path Traversal nos uploads, logs JSON estruturados com Pino + Correlation ID (`X-Request-Id`), Graceful Shutdown e uma suíte E2E de 7 cenários rodando contra API e PostgreSQL reais validando isolamento cross-tenant."

---

## 2. Anatomia do Valor do Projeto (O que destacar ao entrevistador)

| Dimensão | O que o Estoque.OS demonstra na prática |
|---|---|
| **Problema resolvido** | Substitui planilhas soltas e sistemas single-tenant por controle multi-filial à prova de furos de estoque sob concorrência, com sigilo por cargo e preservação total do histórico financeiro/contábil. |
| **Proposta de valor** | ERP/PDV leve na nuvem com onboarding instantâneo de novas redes (`Organizacao + Loja Matriz + ADMIN` em 1 transação), importação em lote de até 5.000 itens, estornos auditáveis e relatórios executivos PDF A4. |
| **Principais componentes** | Frontend SPA (React 19 + Vite 7 + Zustand 5 + Tailwind + Recharts), Backend Monólito Modular REST (Node.js ESM + Express 5 + Prisma 6 + ExcelJS, 57 rotas em 8 módulos), PostgreSQL Neon (10 models, 4 enums, 9 migrations) e Cloudinary (pastas isoladas por tenant). |
| **Decisões técnicas de destaque** | Resolução centralizada de tenant no servidor (`tenantScope.js`); lock pessimista ordenado (`ORDER BY id ASC FOR UPDATE` e `FOR UPDATE OF p`) + `Idempotency-Key` + debounce `1,2s`; demissão física auditável (`RegistroDesligamento` + snapshots + `ON DELETE SET NULL`); SQL nativo (`$queryRaw`) + índices compostos + `userCache` com invalidação imediata; importação de planilhas em 2 fases (`preview` + `commit` atômico). |
| **Engenharia de Software aplicada** | Arquitetura em camadas (`Routes -> Middlewares -> tenantScope -> Controllers -> Services -> Prisma`), Multi-Tenancy, RBAC, transações ACID, prevenção de deadlock, AppSec (OWASP: XSS, Formula Injection, Path Traversal, algoritmo JWT estrito, rate limiting), observabilidade (`Pino` + `X-Request-Id`), Graceful Shutdown e testes E2E reais (`7/7`). |

---

## 3. Os 8 Maiores Diferenciais Técnicos do Projeto

Para cada diferencial abaixo, você tem o roteiro exato de **problema -> solução real no código -> conceito de engenharia -> como falar na entrevista**.

---

### Diferencial 1 — Controle de Concorrência e Prevenção de Deadlocks em Pedidos Multi-Item

1. **Qual problema existe:**
   Em sistemas de vendas e estoque, duas transações concorrentes podem ler o mesmo saldo de um produto e debitar simultaneamente (*race condition* / *lost update*), gerando saldo negativo ou furo contábil. Além disso, em carrinhos com vários produtos, se a Transação A travar o Produto 1 e depois tentar o Produto 2 enquanto a Transação B travou o Produto 2 e tenta o Produto 1, ocorre **deadlock circular** no PostgreSQL.
2. **Como o projeto resolve (verificado em `backend/src/services/orderService.js` e `backend/src/services/productService.js`):**
   - Em `createOrder`: agrupa itens repetidos do carrinho em um `Map` e ordena os IDs de forma determinística crescente (`sort((a, b) => a.produtoId - b.produtoId)`).
   - Abre `prisma.$transaction` e executa lock pessimista em lote ordenado:
     `SELECT id, nome, preco, quantidade, ativo, "lojaId" FROM "Produto" WHERE id = ANY(...) AND "organizacaoId" = ... AND "lojaId" = ... ORDER BY id ASC FOR UPDATE`.
   - Só **após** adquirir a trava valida existência (`404`), produto ativo (`400`) e estoque suficiente (`400`), calcula os novos saldos, grava `Pedido`, `ItemPedido`, atualiza `Produto` e espelha no livro-razão `Movimento`.
   - Em `cancelOrder`: trava primeiro o `Pedido` (`FOR UPDATE`), carrega os `ItemPedido` ordenados por `produtoId ASC` e trava os `Produto` na mesma ordem crescente antes de reverter saldos e gerar movimentos com `estorno = true`.
   - Em `adjustProductStock` (`productService.js`): faz `JOIN "Loja"` e usa **`FOR UPDATE OF p`** especificamente, travando apenas a linha do produto e evitando travar desnecessariamente a linha da tabela `"Loja"` para outras vendas simultâneas na mesma filial.
3. **Conceito de Engenharia de Software envolvido:**
   Transações ACID, *Pessimistic Row-Level Locking* (`SELECT ... FOR UPDATE`), Prevenção de Deadlock por Ordenação Determinística de Recursos (*Lock Ordering*) e minimização de escopo de trava (`FOR UPDATE OF`).
4. **Como apresentar ao entrevistador:**
   > "Em controle de estoque, fazer `findUnique` e depois `update` abre brecha clássica para *race condition*. No Estoque.OS, toda criação de pedido multi-item e todo estorno rodam em `prisma.$transaction` com `SELECT ... FOR UPDATE`, e eu ordeno explicitamente os IDs dos produtos em ordem crescente antes de travar as linhas. Assim, duas vendas concorrentes com os mesmos itens nunca entram em deadlock circular — uma espera a outra commitar e já lê o saldo atualizado. E no ajuste unitário com `JOIN` em `Loja`, usei `FOR UPDATE OF p` justamente para travar só o produto e não serializar a loja inteira."

---

### Diferencial 2 — Proteção Contra Duplicidade (Idempotência por Tenant + Debounce de Clique Duplo)

1. **Qual problema existe:**
   Em conexões instáveis ou telas de PDV/balcão, um operador ansioso pode clicar duas vezes em "Finalizar Venda", ou uma retentativa de rede após timeout pode reenviar o mesmo `POST`, debitando o estoque em dobro e duplicando o faturamento.
2. **Como o projeto resolve (verificado em `backend/src/services/orderService.js` e `backend/src/services/productService.js`):**
   - **Idempotência isolada por tenant:** `createOrder` e `adjustProductStock` aceitam cabeçalho `Idempotency-Key`, compondo chave isolada (`${orgId}:${lojaId}:${key}` em pedidos; `${orgId}:${key}` em ajustes) com TTL de **10 minutos** e limpeza periódica a cada 5 min via `setInterval(...).unref()`.
   - **Máquina de estados da chave:** ao iniciar a operação, registra `status: "PROCESSING"`. Se uma requisição igual chegar simultaneamente, responde `409 Conflict` ("já está sendo processado"). Ao concluir, atualiza para `status: "DONE"` guardando o resultado — novas repetições recebem o resultado já salvo sem reexecutar a escrita. Se a transação falhar no `catch`, a chave é removida para não bloquear retentativa legítima.
   - **Debounce complementar:** em `adjustProductStock`, quando não há `Idempotency-Key` explícita, uma janela de `1200 ms` (`recentOperations`) por assinatura `${orgId}_${userId}_${produtoId}_${tipo}_${qtd}` bloqueia cliques duplos com HTTP `429`.
3. **Conceito de Engenharia de Software envolvido:**
   Idempotência em APIs REST, controle de reentrância concorrente e proteção contra duplicidade de efeitos colaterais financeiros.
4. **Como apresentar ao entrevistador:**
   > "Como a API roda na nuvem e pode sofrer latência ou clique duplo no balcão, implementei suporte a `Idempotency-Key` escopada por organização e loja com TTL de 10 minutos. Se o pedido ainda estiver em processamento, uma duplicata recebe `409`; se já finalizou, devolvemos o mesmo pedido sem baixar o estoque de novo; e se deu erro na transação, limpamos a chave para permitir uma nova tentativa limpa."

---

### Diferencial 3 — Isolamento Multi-Organização e Multi-Filial Centralizado + RBAC em Dois Portais

1. **Qual problema existe:**
   Em aplicações SaaS multi-tenant, esquecer o filtro `organizacaoId` ou confiar no `lojaId` enviado pelo frontend abre brechas críticas de **IDOR / Broken Access Control**, permitindo que um funcionário veja ou altere dados de outra filial ou de outra empresa cliente.
2. **Como o projeto resolve (verificado em `backend/src/utils/tenantScope.js`, `backend/src/middlewares/authMiddleware.js`, `backend/src/middlewares/roleMiddleware.js`, `backend/src/services/authService.js` e `backend/src/config/cloudinaryConfig.js`):**
   - **Portais separados na autenticação:** `/admin/login` aceita apenas `ADMIN` (rejeita `GERENTE`/`OPERADOR` com `403`); `/login` aceita apenas `GERENTE`/`OPERADOR` (rejeita `ADMIN` com `403`). Se um mesmo e-mail existir em 2+ organizações ativas, `POST /auth/login` devolve `{ requiresOrgSelection: true, organizations }`.
   - **Resolvedor central de escopo (`tenantScope.js`):** todo controller chama `resolveReadScope(req)` (leitura) ou `resolveWriteStore(req)` (escrita). Para não-`ADMIN`, qualquer `X-Loja-Id`, query ou body é **ignorado** — o escopo fica travado na `req.user.lojaId`. Para `ADMIN`, qualquer `X-Loja-Id` é validado no banco contra `organizacaoId`, retornando `404` em tentativas cross-tenant (sem vazar se a loja existe em outra organização).
   - **Escrita inteligente para `ADMIN`:** se o `ADMIN` estiver visualizando `"Todas as Lojas"`, `resolveWriteStore` consulta `take: 2` lojas ativas — se houver exatamente 1 filial ativa, seleciona automaticamente; se houver 2+, exige escolha explícita (`400`).
   - **Sigilo de `OPERADOR`:** além do bloqueio RBAC (`permit(...)`), serviços de pedidos, movimentos e relatórios forçam `vendedorRefId = req.user.id` para `OPERADOR`.
   - **Isolamento físico de mídia:** `getTenantFolder` segrega arquivos no Cloudinary em `estoque-os/organizacoes/<org>/lojas/<loja>/<subpasta>`.
   - **Prova automatizada:** suíte E2E `multitenant_audit.test.mjs` com `7/7` cenários reais aprovados contra API + PostgreSQL Neon.
3. **Conceito de Engenharia de Software envolvido:**
   Multi-Tenancy (Shared Database, Shared Schema com isolamento lógico estrito), RBAC, *Defense in Depth*, prevenção de BOLA/IDOR e segregação de armazenamento por tenant.
4. **Como apresentar ao entrevistador:**
   > "Eu centralizei toda a governança de tenant em um módulo dedicado (`tenantScope.js`) dividido em escopo de leitura e escopo de escrita. O servidor nunca confia no frontend para definir qual filial um gerente ou operador acessa: só o `ADMIN` pode alternar filiais via `X-Loja-Id`, e toda troca é validada no banco contra a organização da sessão retornando `404` para acessos cross-tenant. E essa blindagem não ficou só na teoria — escrevi uma suíte E2E de 7 cenários rodando contra API e Postgres reais para comprovar isolamento entre empresas e restrições por cargo."

---

### Diferencial 4 — Demissão Física Auditável Sem Quebra de Histórico Contábil

1. **Qual problema existe:**
   Quando um vendedor é demitido, apagar a linha de `Usuario` normalmente quebra chaves estrangeiras ou apaga o histórico de vendas; já mantê-lo na tabela `Usuario` com soft delete bloqueia reuso do e-mail, mantém dados de credencial/avatar ocupando espaço e exige filtros extras em toda rotina de login e gestão.
2. **Como o projeto resolve (verificado em `backend/prisma/schema.prisma` e `backend/src/services/userService.js`):**
   - `Pedido` e `Movimento` possuem FK opcional `usuarioId` com **`onDelete: SetNull`**, combinada a colunas de snapshot imutáveis (`vendedorRefId`, `vendedorNomeSnapshot`, `vendedorEmailSnapshot`, `vendedorMatriculaSnapshot`, `vendedorDataAdmissaoSnapshot`, `vendedorDataDesligamentoSnapshot`).
   - Em `DELETE /users/:id`, tudo roda em `prisma.$transaction`: bloqueia autoexclusão e remoção do último `ADMIN ATIVO`, atualiza snapshots de desligamento, faz `upsert` na tabela permanente **`RegistroDesligamento`** (mesmo se o vendedor teve `0` vendas), executa `tx.usuario.delete` (exclusão física), apaga o avatar no Cloudinary (`cleanupStoredMedia`), derruba a sessão imediatamente via `invalidateUserCache(targetId)` e compila o **Relatório Final de Desligamento mês a mês** (reemissível a qualquer momento via `GET /users/:refId/dismissal-report`).
   - Enquanto isso, catálogo (`Produto`, `Categoria`, `Fornecedor`, `Loja`) usa **Soft Delete inteligente**: se `DELETE` atingir um item com histórico vinculado, o service converte automaticamente em inativação lógica (`ativo = false`) sem gerar erro `500` de FK (`P2003`).
3. **Conceito de Engenharia de Software envolvido:**
   Separação de ciclo de vida de identidade vs. histórico contábil, *Snapshot Pattern*, integridade referencial controlada (`ON DELETE SET NULL`), *Soft Delete* seletivo e trilha de auditoria.
4. **Como apresentar ao entrevistador:**
   > "Em vez de aplicar o mesmo padrão cegamente em todas as tabelas, escolhi a estratégia de exclusão certa para cada entidade. No catálogo, uso *soft delete* automático para não quebrar itens já vendidos. Já na demissão de colaboradores, eu excluo fisicamente o registro de `Usuario` e o avatar — liberando e-mail e credenciais — mas `ON DELETE SET NULL` preserva os pedidos e movimentações ligados a snapshots imutáveis do vendedor e a uma tabela permanente `RegistroDesligamento`. Assim o faturamento, o ranking com ex-vendedores e o relatório mensal de desligamento em PDF continuam 100% intactos."

---

### Diferencial 5 — Eliminação de N+1 com SQL Nativo (`$queryRaw`) e Cache de Sessão com Invalidação Atômica

1. **Qual problema existe:**
   Em arquiteturas hospedadas em nuvem separada (API no Render + PostgreSQL no Neon), cada ida ao banco custa latência WAN (~140 ms). Fazer consultas N+1 em rankings de vendedores e consultar o banco no `authMiddleware` a cada clique degrada rapidamente o tempo de resposta — na auditoria baseline de 08/11/2026, endpoints analíticos chegavam a `3.117,9 ms` sob concorrência.
2. **Como o projeto resolve (verificado em `backend/src/services/movementService.js`, `backend/src/services/productService.js`, `backend/src/services/supplierService.js`, `backend/src/middlewares/authMiddleware.js` e `backend/prisma/schema.prisma`):**
   - **Agregação no banco via `$queryRaw` parametrizado:** rankings de desempenho (`/movements/performance`), estatísticas por usuário (`/movements/user-stats`), giro por fornecedor (`/suppliers/stats`) e patrimônio total em estoque (`/products/stats`) agregam direto no PostgreSQL ignorando `estorno = true` e pedidos `CANCELADO`.
   - **Índices compostos multi-tenant:** `[organizacaoId, lojaId, ativo]`, `[organizacaoId, lojaId, data]`, `[organizacaoId, vendedorRefId, data]`, `[lojaId, status, tipo, createdAt]`, entre outros.
   - **Cache de sessão com invalidação imediata:** `userCache` (`Map` com TTL de `60s` e purga a cada `30s` com `.unref()`) economiza ~`140 ms` por requisição autenticada em cache hit. E para não sacrificar segurança, qualquer alteração de usuário, suspensão (`SUSPENSO`), férias (`FERIAS`), demissão ou inativação de loja chama **`invalidateUserCache(...)`** na hora — derrubando imediatamente o acesso com `403`/`401`. O mesmo cuidado vale para `namesCacheByScope` (TTL `30s`).
3. **Conceito de Engenharia de Software envolvido:**
   Otimização orientada a gargalo real (eliminação de N+1), SQL analítico parametrizado, indexação composta alinhada a padrões de leitura e *In-Memory Caching* com invalidação ativa em escritas.
4. **Como apresentar ao entrevistador:**
   > "Quando medi o sistema rodando entre Render e Neon, dois gargalos saltaram aos olhos: N+1 nos rankings de vendedores (chegando a mais de 3 segundos na baseline) e ~140 ms de latência WAN toda vez que o middleware de auth consultava o banco. Resolvi o primeiro reescrevendo as agregações em SQL nativo parametrizado (`$queryRaw`) apoiado por índices compostos por `organizacaoId` e `lojaId`. E para o middleware de autenticação, criei um cache em memória de 60 segundos com invalidação ativa imediata sempre que alguém é suspenso, sai de férias, é demitido ou tem a loja desativada — ganhando velocidade sem abrir brecha de segurança."

---

### Diferencial 6 — Motor Nativo de Planilhas `.xlsx`/`.csv` em Duas Fases com Defesa Contra Formula Injection

1. **Qual problema existe:**
   Importar milhares de produtos direto no banco costuma gerar cargas parciais corrompidas quando a linha 800 tem um preço inválido; além disso, exportar dados digitados por usuários para Excel/CSV sem sanitização permite **CSV/Excel Formula Injection** (células começando com `=`, `+`, `-`, `@` executando comandos ao abrir a planilha).
2. **Como o projeto resolve (verificado em `backend/src/services/productSpreadsheetService.js` e `backend/src/utils/sanitizers.js`):**
   - Implementado nativamente em Node.js com `ExcelJS` (sem precisar manter um microserviço Python extra), com teto rígido de `5.000` linhas (`MAX_IMPORT_ROWS`) e `2 MB` para proteger memória e Event Loop.
   - **Duas fases explícitas (`POST /products/import`):**
     - `mode=preview`: lê `.xlsx` ou `.csv`, normaliza cabeçalhos sem acento, trata formato numérico brasileiro (`R$ 1.250,50`) e internacional, valida todas as linhas em memória e lista erros e novas categorias/fornecedores sem tocar no banco.
     - `mode=commit`: grava tudo atomicamente dentro de `prisma.$transaction` (ou aborta integralmente com `400` se existir qualquer linha inválida).
   - **Exportação segura (`GET /products/export`):** toda célula passa por `sanitizeSpreadsheetCell` (regex `/^[=+\-@\t\r]/`), prefixando apóstrofo `'` para neutralizar fórmulas.
3. **Conceito de Engenharia de Software envolvido:**
   Validação *Dry-Run / Two-Phase Import*, atomicidade *All-or-Nothing*, proteção de recursos (bounding limits) e segurança contra Formula Injection.
4. **Como apresentar ao entrevistador:**
   > "Para migração de estoque de planilhas, evitei importar linha a linha deixando dados pela metade em caso de erro. Construí um motor nativo em Node com ExcelJS em duas fases: um `preview` em memória que normaliza números BR/US e mostra exatamente quais linhas falharam e quais categorias novas serão criadas, seguido por um `commit` atômico em transação até o teto seguro de 5.000 linhas. E na exportação, todas as células passam por `sanitizeSpreadsheetCell` para neutralizar Formula Injection no Excel."

---

### Diferencial 7 — Integridade Financeira com `Decimal(10, 2)`, Congelamento de Preços e Estornos Contábeis

1. **Qual problema existe:**
   Armazenar dinheiro em `Float` gera imprecisão binária (`0.1 + 0.2 !== 0.3`); usar o preço atual do produto nos relatórios altera o passado após reajustes; e deletar um pedido cancelado apaga o rastro de auditoria ou distorce métricas quando um estorno é somado como venda/reposição comum.
2. **Como o projeto resolve (verificado em `backend/prisma/schema.prisma`, `backend/src/services/orderService.js` e `backend/src/services/movementService.js`):**
   - Todos os campos monetários usam `Decimal @db.Decimal(10, 2)` (`numeric(10,2)` no PostgreSQL).
   - `ItemPedido` congela `produtoNomeSnapshot`, `precoUnitario` e `subtotal` no ato da compra.
   - O cancelamento (`POST /orders/:id/cancel`, restrito a `ADMIN` e `GERENTE`) **nunca deleta** o pedido: reverte o estoque atomicamente, marca `status = CANCELADO` e `statusPagamento = ESTORNADO` com auditoria (`canceladoPorRefId`, `canceladoPorNome`, `canceladoEm`, `motivoCancelamento`) e insere movimentos inversos marcados com **`estorno = true`**.
   - Todas as consultas de faturamento, rankings, fornecedores e relatórios PDF filtram explicitamente `estorno = false` e pedidos `CONCLUIDO`.
3. **Conceito de Engenharia de Software envolvido:**
   Aritmética decimal exata, imutabilidade de livro-razão (estorno por lançamento compensatório em vez de exclusão), *Audit Trail* e integridade analítica.
4. **Como apresentar ao entrevistador:**
   > "Eu tratei a camada financeira seguindo lógica de livro-razão: valores em `Decimal(10, 2)`, preços congelados em `ItemPedido` e cancelamentos tratados por lançamento compensatório, nunca por `DELETE`. Quando um gerente ou admin estorna um pedido, o sistema reverte o estoque em transação, marca o pedido como `CANCELADO`/`ESTORNADO` com motivo e responsável, e registra movimentos inversos com `estorno = true` — que são excluídos automaticamente de todos os cálculos de faturamento e ranking."

---

### Diferencial 8 — Hardening de Segurança (AppSec), Observabilidade e Confiabilidade Operacional

1. **Qual problema existe:**
   Muitos projetos funcionam bem em `localhost`, mas quebram ou expõem brechas em nuvem: rate limiter contando o IP do proxy em vez do cliente, JWT aceitando algoritmo fraco, vazamento de stack trace em erros 500, uploads aceitando arquivos disfarçados ou deixando lixo no disco, XSS em relatórios HTML/PDF e conexões de banco derrubadas abruptamente em deploys.
2. **Como o projeto resolve (verificado em `backend/src/index.js`, `backend/src/config/multerConfig.js`, `backend/src/config/cloudinaryConfig.js`, `backend/src/utils/sanitizers.js`, `backend/src/utils/errorHandler.js`, `backend/src/middlewares/requestLogger.js` e `backend/src/config/logger.js`):**
   - **Autenticação e boot seguro:** fail-fast em produção se `JWT_SECRET` for ausente ou `< 16` caracteres; `jwt.verify` travado em `{ algorithms: ["HS256"] }`; regex estrito `^Bearer\s+(\S+)$`; senhas em `bcryptjs` custo 10.
   - **Borda HTTP:** `app.set("trust proxy", 1)` para IP real atrás do Render; `Helmet` + `CORS` multi-origem normalizado; limite `1 MB` em JSON/urlencoded; `/uploads` com `dotfiles: "ignore"`; Rate Limiting em 3 níveis (`400/15min` global, `25/15min` login, `15/1h` cadastro).
   - **Uploads e mídia:** whitelist dupla (extensão regex ancorada + MIME `Set`), nomes com `crypto.randomBytes(4)`, limite `5 MB`, timeout rígido de `10s` (`Promise.race`) no Cloudinary, limpeza garantida do arquivo temporário no `finally`, e proteção contra Path Traversal (`removeLocalUploadIfSafe` via `path.resolve`).
   - **Prevenção de XSS e sigilo de erros:** `sanitizeSafeUrl` bloqueando `javascript:`/`data:`, `escapeHtml` nos 4 geradores de PDF A4, e `errorHandler.js` ocultando detalhes internos em erros `>= 500` não-operacionais (e `/test-db` omitindo `details` em produção).
   - **Observabilidade e ciclo de vida:** `Pino` (colorido em dev, JSON puro em prod) + Correlation ID `X-Request-Id` (UUID v4) medindo `durationMs` por requisição + **Graceful Shutdown** (`SIGTERM`/`SIGINT` fechando servidor HTTP -> `prisma.$disconnect()` com timeout de contingência de `10s` `.unref()`).
3. **Conceito de Engenharia de Software envolvido:**
   OWASP AppSec, *Fail-Fast Configuration*, *Structured Logging* com Request Correlation e *Graceful Shutdown*.
4. **Como apresentar ao entrevistador:**
   > "Eu quis ir além do CRUD funcionando e aplicar práticas reais de operação em produção. Por isso configurei `trust proxy` para o rate limiting em 3 níveis enxergar o IP real atrás do Render, travei o JWT em `HS256` com fail-fast de segredo no boot, blindei uploads com validação dupla de extensão e MIME mais timeout de 10s e limpeza garantida no `finally`, protegi os 4 geradores de PDF contra XSS com `escapeHtml`, adicionei logs JSON com Pino + `X-Request-Id` e implementei Graceful Shutdown para fechar conexões do PostgreSQL de forma limpa em cada deploy."
