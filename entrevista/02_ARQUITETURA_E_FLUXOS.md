# 02 — Funcionamento Ponta a Ponta e Arquitetura

> **Objetivo desta etapa:** Demonstrar domínio estrutural completo do **Estoque.OS** — como frontend, backend, banco e Cloudinary conversam, por onde os dados passam, qual a responsabilidade exata de cada camada e como resumir tudo com clareza em 1 a 2 minutos na entrevista.

---

## 1. Arquitetura Geral da Aplicação (Em Texto com Setas)

O **Estoque.OS** segue uma arquitetura **Cliente-Servidor desacoplada**, composta por uma **SPA em React 19** hospedada na Vercel e um **Monólito Modular RESTful em Node.js + Express 5** hospedado no Render, persistindo dados no **PostgreSQL (NeonDB com PgBouncer)** e mídias no **Cloudinary**.

```text
Usuário (ADMIN / GERENTE / OPERADOR no Browser)
  -> Frontend SPA (React 19 + Vite 7 + Zustand 5 + Tailwind · Vercel)
       Portais separados: /admin/login (ADMIN) e /login (GERENTE/OPERADOR)
       Estado global: useAuthStore (JWT), useTenantStore (X-Loja-Id), useUserStore, useThemeStore
       Cliente HTTP centralizado: apiClient.js (Fetch API + Bearer + X-Loja-Id + toast cold-start + interceptor 401)
  -> Backend API REST (Node.js ESM + Express 5 · Render · 57 rotas)
       1. Borda global (index.js):
            trust proxy (1) -> Helmet -> CORS multi-origem -> express.json(1mb)
            -> requestLogger (Pino JSON + X-Request-Id UUID v4 + durationMs)
            -> apiLimiter (400 req / 15 min / IP)
       2. Roteamento por domínio (routes/*.js — 8 módulos):
            /auth (rate limits próprios) | /stores | /users | /products | /categories | /suppliers | /orders | /movements
            -> authMiddleware (Bearer estrito + JWT HS256 + userCache 60s)
            -> permit(...roles) (RBAC: ADMIN / GERENTE / OPERADOR)
            -> validateRequest / Multer (upload 5MB com whitelist extensão + MIME)
       3. Controladores e Escopo Multi-Tenant (controllers/*.js + utils/tenantScope.js):
            Extrai params/query/body/file -> resolveReadScope(req) ou resolveWriteStore(req)
            -> delega para Service
       4. Serviços de Domínio (services/*.js):
            Regras de negócio -> Idempotência / Debounce / Cache -> prisma.$transaction
            -> Lock Pessimista (FOR UPDATE ordenado) -> Prisma ORM ou SQL nativo ($queryRaw)
       5. Tratamento Global de Erros (utils/errorHandler.js):
            Mapeia AppError, MulterError, JSON inválido e Prisma (P2002/P2025/P2003)
            -> Log estruturado Pino com requestId -> JSON seguro (suprime detalhes em 500 não-operacional)
  -> Camada Externa de Dados e Mídia
       -> PostgreSQL Neon (via PrismaClient singleton + endpoint pooler PgBouncer)
       -> Cloudinary CDN (estoque-os/organizacoes/<org>/lojas/<loja>/<subpasta>, timeout 10s + fs.unlink no finally)
```

---

## 2. Organização das Responsabilidades por Módulo e Camada

### 2.1 Os 8 Módulos de Domínio da API (`57` rotas HTTP + `/uploads`)

| Módulo / Prefixo | Rotas | Responsabilidade Principal |
|---|---:|---|
| **Diagnóstico (`/`, `/test-db`, `/uploads`)** | `2` + estático | Healthcheck de liveness (`/`), teste de conectividade PostgreSQL (`/test-db` sem vazar `details` em produção) e entrega local de `/uploads` com `dotfiles: "ignore"`. |
| **Autenticação (`/auth`)** | `2` | `POST /auth/login` (com `loginLimiter` `25/15min`, separação de portais e seletor multi-organização) e `POST /auth/register` (com `registerLimiter` `15/1h`, criando `Organizacao + Loja Matriz + ADMIN` atomicamente). |
| **Lojas (`/stores`)** | `6` | CRUD de filiais, inativação/reativação (`PATCH /:id/status`) com invalidação imediata de `userCache`, trava contra desativar/excluir a última loja ativa e Soft Delete automático quando há histórico. |
| **Usuários & RH (`/users`)** | `11` | Perfil próprio (`/me` bloqueando alteração de `role`), `GET /names` (com `namesCacheByScope` 30s), CRUD de equipe com matrícula determinística (`MAT-00001`), transferência de loja (`PATCH /:id/store`), situação funcional (`ATIVO`/`SUSPENSO`/`FERIAS` com bloqueio imediato `403`), demissão física auditável (`DELETE /:id`) e reemissão de relatório de desligamento (`GET /:refId/dismissal-report`). |
| **Produtos & Planilhas (`/products`)** | `12` | Catálogo paginado por filial, KPIs agregados (`/stats` com `$queryRaw`), Soft Delete inteligente, ajuste unitário seguro (`POST /:id/adjust` com `FOR UPDATE OF p`, idempotência e debounce `1,2s`), download de modelo, importação em 2 fases (`preview`/`commit`, até `5.000` linhas) e exportação `.xlsx`/`.csv` protegida contra Formula Injection. |
| **Categorias (`/categories`)** | `6` | CRUD de categorias com unicidade por filial (`@@unique([lojaId, nome])`) e Soft Delete automático se houver produtos vinculados. |
| **Fornecedores (`/suppliers`)** | `8` | CRUD de fornecedores por filial, Soft Delete inteligente e estatísticas de giro em SQL nativo (`/stats`) ignorando estornos e cancelamentos. |
| **Pedidos & Estornos (`/orders`)** | `5` | Listagem paginada com busca por matrícula/código/comprovante e sigilo de `OPERADOR`, criação atômica multi-item (`POST /orders` com `ORDER BY id ASC FOR UPDATE` e `Idempotency-Key`), atualização de comprovante (`PATCH /:id/proof`) e cancelamento/estorno supervisionado (`POST /:id/cancel`, restrito a `ADMIN`/`GERENTE`). |
| **Movimentações & Desempenho (`/movements`)** | `5` | Livro-razão paginado (`GET /`), estatísticas agregadas por vendedor (`/user-stats`), dados consolidados de relatório de vendas (`/sales-report`), ranking de vendedores melhor -> pior preservando posição real (`/performance`) e raio-X individual `1m`/`6m`/`1y` + meses trabalhados (`/performance/:refId`). |

### 2.2 Organização Interna das Camadas

1. **`backend/src/index.js`:** bootstrap do servidor, validação *fail-fast* de `JWT_SECRET` em produção, middlewares globais, healthchecks, montagem das rotas, `errorHandler` final e **Graceful Shutdown** (`SIGTERM`/`SIGINT`).
2. **`backend/src/routes/*.js`:** encadeamento declarativo de middlewares por rota (`rateLimit`, `authMiddleware`, `permit(...)`, `validateRequest`, `upload`/`uploadComprovante`) apontando para o controller.
3. **`backend/src/middlewares/*.js`:** autenticação JWT + cache de sessão (`authMiddleware.js`), autorização RBAC (`roleMiddleware.js`), validação de entrada (`validationMiddleware.js`) e telemetria HTTP com Correlation ID (`requestLogger.js`).
4. **`backend/src/controllers/*.js`:** camada fina de tradução HTTP -> chama `resolveReadScope` ou `resolveWriteStore` (`tenantScope.js`), gerencia upload de mídia via Cloudinary quando há `req.file` e delega ao service.
5. **`backend/src/services/*.js`:** concentra regras de negócio, transações Prisma (`$transaction`), locks pessimistas, idempotência, SQL nativo (`$queryRaw`) e limpeza de mídia antiga (`cleanupStoredMedia`).
6. **`backend/src/config/` e `backend/src/utils/`:** clientes singleton (`prismaClient.js`, `cloudinaryConfig.js`, `logger.js`, `multerConfig.js`) e utilitários críticos (`tenantScope.js`, `errorHandler.js`, `sanitizers.js`, `matriculaHelper.js`).

> **Nota transparente sobre Repositories:** o backend **não** possui uma camada separada de `repositories/`. Os `services` utilizam diretamente o singleton `prisma` (Prisma ORM + `$queryRaw`), mantendo o código direto e sem camadas de repasse desnecessárias num monólito modular desse porte.

---

## 3. Comunicação, Processamento, Segurança, Erros e Integrações

### Comunicação Frontend <-> Backend
- Centralizada em `frontend/src/services/api/apiClient.js` sobre `Fetch API` nativa (com apenas 2 chamadas `fetch()` legadas residuais em `EditarItem.jsx`, já mapeadas em `06`).
- Injeta automaticamente `Authorization: Bearer <token>` (lido de `localStorage["auth-token"]`) e `X-Loja-Id: <id>` (lido de `localStorage["tenant-scope"]` quando o `ADMIN` escolhe uma filial específica).
- Interceptor de resposta em `handleResponse`: em HTTP `401` fora das rotas públicas (`/auth`, `/login`, `/admin/login`), limpa o `localStorage` e redireciona automaticamente para `/admin/login` ou `/login`.
- Resiliência visual ao cold-start do Render: integra-se ao `serverToast.js` para avisar o usuário que a API pode estar acordando *(com uma ressalva real de implementação sobre `delay(1000)` documentada no arquivo `06`)*.

### Processamento Síncrono vs. Assíncrono
- **Síncrono no ciclo HTTP (com I/O assíncrono no Event Loop):** todas as 57 rotas — incluindo criação/estorno de pedidos, upload de mídia para Cloudinary (timeout 10s), importação/exportação `ExcelJS` (teto `5.000` linhas / `2 MB`) e agregações SQL — respondem dentro do mesmo ciclo requisição-resposta HTTP.
- **Rotinas em background no processo Node.js:** apenas timers leves `setInterval(...).unref()` para expiração de entradas em memória (`userCache` a cada `30s`; `orderIdempotencyStore`, `idempotencyStore` e `recentOperations` a cada `5 min`). O `.unref()` impede que esses timers travem o encerramento do processo no Graceful Shutdown.
- **O que NÃO existe hoje:** não há filas externas (RabbitMQ, Kafka, BullMQ) nem processos workers separados — decisão alinhada ao perfil síncrono de PDV/balcão e baixo custo operacional do projeto atual.

### Autenticação e Autorização (RBAC + Escopo)
1. **Login (`POST /auth/login`):** valida senha com `bcryptjs` (custo 10), impõe segregação de portais (`admin` vs `loja`), desambigua usuários em múltiplas organizações ativas, bloqueia `SUSPENSO`/`FERIAS`/org inativa/loja inativa com `403`, e assina JWT `HS256` válido por `8h`.
2. **Validação em cada rota (`authMiddleware.js`):** exige cabeçalho estrito `^Bearer\s+(\S+)$`, verifica assinatura travada em `{ algorithms: ["HS256"] }`, consulta `userCache` (`60s`, invalidado imediatamente em escritas de usuário/loja) ou busca no banco validando estado ativo.
3. **RBAC + Sigilo:** `permit(...roles)` valida o cargo na rota; `tenantScope.js` garante isolamento de organização e filial; e os serviços restringem `OPERADOR` ao próprio `vendedorRefId`.

### Tratamento de Erros (`backend/src/utils/errorHandler.js`)
- Classe operacional `AppError(message, statusCode)` para violações intencionais de validação/negócio (`400`, `401`, `403`, `404`, `409`, `429`).
- Middleware global `errorHandler` normaliza erros de terceiros:
  - `MulterError` -> `400` (arquivo acima de 5 MB ou falha de upload);
  - `entity.parse.failed` -> `400` (JSON malformado);
  - Prisma `P2002` -> `409` (violação de unicidade);
  - Prisma `P2025` -> `404` (registro não encontrado);
  - Prisma `P2003` -> `400` (referência de relacionamento inválida).
- Grava log estruturado via Pino (`logger.error` com stack para `>= 500`; `logger.warn` para `< 500`) contendo `requestId`, método, rota, status e usuário.
- **Sigilo em produção:** qualquer erro `>= 500` que não seja instância de `AppError` tem a mensagem substituída por `"Erro interno no servidor. Tente novamente mais tarde."`, impedindo vazamento de SQL ou stack trace.

### Integrações Externas
- **PostgreSQL NeonDB:** acessado via singleton `PrismaClient` conectado ao endpoint `-pooler` (PgBouncer) com `&connect_timeout=15`.
- **Cloudinary CDN:** uploads organizados em `estoque-os/organizacoes/<org>/lojas/<loja>/<subpasta>` com timeout de `10s` via `Promise.race`, limpeza garantida do arquivo temporário local no `finally` e remoção de mídia antiga via `cleanupStoredMedia` / `deleteFromCloudinary`.
- **PDF A4 nativo no Frontend:** 4 geradores HTML imprimíveis (`ModalExportarRelatorio.jsx`, `DesempenhoVendedores.jsx`, `ModalRelatorioDesligamento.jsx`, `Pedidos.jsx`), todos higienizados contra XSS com `escapeHtml` — sem dependência de servidor Headless Chrome/Puppeteer.

---

## 4. Ciclo de Vida das 5 Operações Críticas (Fluxos em Texto com Setas)

### Fluxo 1 — Autenticação Multi-Organização com Portais Separados (`POST /auth/login`)

```text
Usuário informa e-mail + senha no portal (/admin/login ou /login)
  -> Frontend envia POST /auth/login com { email, senha, portal: "admin" | "loja", organizacaoSlug? }
  -> loginLimiter verifica cota do IP (25 req / 15 min)
  -> validateRequest confirma presença de email e senha
  -> authService.authenticateUser:
       Se organizacaoSlug informado -> busca organizacao por slug -> busca usuario por @@unique([organizacaoId, email])
       Se organizacaoSlug omitido   -> busca todos os usuarios com aquele email
       -> bcrypt.compare valida senha contra o hash (custo 10) -> se nenhum bater: HTTP 401
       -> Filtro de portal:
            portal === "admin" e nenhum candidato é ADMIN -> HTTP 403 ("Acesse pelo Portal da Loja")
            portal === "loja"  e só há candidato ADMIN    -> HTTP 403 ("Acesse pelo Portal do Administrador")
       -> Desambiguação Multi-Organização:
            Se restarem 2+ vínculos em organizações/lojas ativas -> retorna { requiresOrgSelection: true, organizations }
            -> Frontend exibe seletor de empresa -> usuário escolhe -> reenvia POST /auth/login com organizacaoSlug
       -> Valida estado funcional:
            situacao === SUSPENSO ou FERIAS -> HTTP 403
            organizacao.ativo === false     -> HTTP 403
            não-ADMIN e loja.ativo === false -> HTTP 403
       -> buildSessionPayload assina JWT (HS256, 8h) e remove campo senha via sanitizeUser
       -> Se ADMIN: consulta e anexa lista de lojas da organização
  -> Frontend persiste token no useAuthStore e entra no /dashboard
```

---

### Fluxo 2 — Pipeline de Uma Requisição Protegida (Auth + Cache + RBAC + Tenant)

```text
Frontend envia requisição com Authorization: Bearer <jwt> (+ opcional X-Loja-Id)
  -> requestLogger gera/propaga X-Request-Id (UUID v4) e marca início (Date.now())
  -> apiLimiter verifica cota global (400 req / 15 min / IP real via trust proxy)
  -> authMiddleware:
       Valida formato /^Bearer\s+(\S+)$/i -> senão 401
       -> jwt.verify(token, JWT_SECRET, { algorithms: ["HS256"] }) -> senão 401
       -> Valida userId inteiro > 0
       -> Consulta userCache em memória (TTL 60s):
            Cache HIT  -> injeta req.user direto (~0ms, economiza ~140ms WAN) -> next()
            Cache MISS -> prisma.usuario.findUnique (com organizacao e loja)
                       -> Conta removida: 401 | SUSPENSO/FERIAS/org ou loja inativa: 403
                       -> Salva em userCache -> injeta req.user -> next()
  -> permit(...allowedRoles): se req.user.role não permitido -> 403
  -> Controller chama tenantScope:
       Leitura (resolveReadScope):
         Não-ADMIN -> trava em req.user.lojaId (ignora X-Loja-Id e query)
         ADMIN     -> "all"/vazio = rede inteira (lojaId: null) | ID numérico = valida no banco se pertence à org (senão 404)
       Escrita (resolveWriteStore):
         Não-ADMIN -> valida no banco se sua loja está ativa (senão 403)
         ADMIN     -> valida loja alvo ativa (400/404); se "Todas as Lojas", auto-seleciona só se houver 1 loja ativa, senão 400
  -> Service executa regra de negócio filtrando por organizacaoId (+ lojaId / vendedorRefId)
  -> Evento res.on('finish') no requestLogger grava log JSON no Pino com requestId, status, durationMs e user
```

---

### Fluxo 3 — Criação de Pedido Multi-Item à Prova de Concorrência (`POST /orders`)

```text
Vendedor fecha carrinho no ModalPedidoMultiItem e envia POST /orders (com Idempotency-Key + comprovante opcional)
  -> authMiddleware -> Multer (uploadComprovante: jpg/png/webp/pdf até 5MB, nome com crypto.randomBytes)
  -> orderController resolve loja alvo via resolveWriteStore(req)
  -> Se houve upload de arquivo:
       getTenantFolder monta estoque-os/organizacoes/<org>/lojas/<loja>/comprovantes
       -> uploadToCloudinary envia com Promise.race timeout 10s
       -> bloco finally executa fs.unlink no temporário local
  -> orderService.createOrder:
       1. Normaliza tipo (VENDA ou REPOSICAO) e valida itens inteiros positivos
       2. Agrupa produtos duplicados do carrinho em Map e ordena por produtoId ASC (previne deadlocks)
       3. Se fornecedorId informado -> valida pertencimento à mesma loja/org
       4. Verifica idempotência em orderIdempotencyStore por `${orgId}:${lojaId}:${key}` (TTL 10 min):
            PROCESSING -> lança HTTP 409 Conflict
            DONE       -> retorna pedido já processado sem reexecutar
            Ausente    -> marca como PROCESSING
       5. Abre prisma.$transaction:
            -> SELECT ... FROM "Produto" WHERE id = ANY(...) AND organizacaoId/lojaId ORDER BY id ASC FOR UPDATE
            -> Para cada item já travado: valida existência (404), ativo === true (400) e saldo >= qtd em VENDA (400)
            -> Calcula subtotais e valorTotal (2 casas) congelando precoUnitario
            -> Sanitiza comprovanteUrl via sanitizeSafeUrl
            -> Cria Pedido (código PED-XXXXXX-NNN + snapshots do vendedor)
            -> Cria cada ItemPedido (produtoNomeSnapshot, precoUnitario, subtotal)
            -> Atualiza saldo em cada Produto
            -> Grava espelho contábil no livro-razão Movimento (estorno: false + snapshots do vendedor)
            -> Commit atômico (se qualquer erro: rollback total + remove chave PROCESSING no catch)
       6. Atualiza orderIdempotencyStore para status DONE com o pedido criado
  -> Responde HTTP 201 com pedido completo
```

---

### Fluxo 4 — Estorno / Cancelamento Supervisionado (`POST /orders/:id/cancel`)

```text
ADMIN ou GERENTE solicita cancelamento do pedido com motivo opcional
  -> authMiddleware -> permit("ADMIN", "GERENTE") (OPERADOR bloqueado com HTTP 403)
  -> orderService.cancelOrder abre prisma.$transaction:
       1. SELECT ... FROM "Pedido" WHERE id = ... AND organizacaoId = ... (+ lojaId se GERENTE) FOR UPDATE
       2. Se não encontrado -> 404 | Se status já for CANCELADO -> 400
       3. Carrega ItemPedido ordenados por produtoId ASC
       4. SELECT ... FROM "Produto" WHERE id = ANY(...) AND lojaId = ... ORDER BY id ASC FOR UPDATE
       5. Para cada item:
            Se pedido era VENDA     -> delta positivo (devolve ao estoque)
            Se pedido era REPOSICAO -> delta negativo (retira do estoque; se saldo ficaria < 0 -> aborta com 400)
            -> Atualiza saldo em Produto
            -> Cria Movimento inverso marcado com estorno = true (ignorado por relatórios financeiros e rankings)
       6. Atualiza Pedido: status = CANCELADO, statusPagamento = ESTORNADO, canceladoPorRefId, canceladoPorNome, canceladoEm, motivoCancelamento
  -> Commit atômico -> retorna pedido atualizado
```

---

### Fluxo 5 — Demissão Física Auditável de Colaborador (`DELETE /users/:id`)

```text
ADMIN aciona demissão do colaborador (com dataDemissao e motivo opcionais)
  -> authMiddleware -> permit("ADMIN")
  -> userService valida governança:
       Bloqueia autoexclusão -> 400
       Bloqueia remoção do último ADMIN ATIVO da organização -> 400
  -> Abre prisma.$transaction:
       1. Atualiza snapshots históricos em Pedido e Movimento do vendedor (vendedorDataDesligamentoSnapshot + matrícula cancelada)
       2. Faz upsert na tabela permanente RegistroDesligamento (vendedorRefId, nome, email, matrícula, role, loja, datas, motivo)
       3. Consulta em paralelo vendas válidas (estorno = false, pedidos CONCLUIDO) e pedidos do período trabalhado
       4. Executa tx.usuario.delete (exclusão física -> FKs usuarioId em Pedido/Movimento viram NULL via ON DELETE SET NULL)
  -> Commit da transação
  -> Pós-transação:
       cleanupStoredMedia remove avatar do Cloudinary (ou pasta local validada contra Path Traversal)
       -> invalidateUserCache(targetId) invalida sessão imediatamente (tokens ativos passam a falhar com 401)
       -> buildDismissalReportPayload gera resumo mensal entre admissão e demissão
  -> Retorna confirmação + relatório pronto para PDF A4 (reemissível depois via GET /users/:refId/dismissal-report)
```

---

## 5. Versão Resumida para Entrevista (Fala de 1 a 2 Minutos)

> "Arquiteturalmente, o Estoque.OS é separado em uma SPA React 19 com Vite e Zustand hospedada na Vercel e um monólito modular REST em Node.js com Express 5 e Prisma hospedado no Render, conectado a um PostgreSQL no Neon com pooler PgBouncer e ao Cloudinary para armazenamento de mídias segregadas por organização e filial.
>
> Toda requisição entra por uma borda bem definida: `trust proxy` para identificar o IP real atrás do Render, Helmet, CORS multi-origem, logger estruturado em JSON com Pino injetando um `X-Request-Id` único por requisição e rate limiting em três níveis. Nas rotas protegidas, o `authMiddleware` valida o JWT restrito a `HS256` e consulta um cache em memória de 60 segundos — economizando cerca de 140 milissegundos de ida ao banco em nuvem, mas sempre invalidado imediatamente quando um usuário é suspenso, transferido, demitido ou tem a loja inativada.
>
> Depois da autenticação, o `roleMiddleware` aplica RBAC (`ADMIN`, `GERENTE`, `OPERADOR`) e cada controller passa pelo `tenantScope.js`, que trava colaboradores na própria loja e valida o cabeçalho `X-Loja-Id` quando o administrador alterna filiais.
>
> Na camada de serviço, as operações críticas seguem consistência transacional estrita: pedidos multi-item e estornos usam `prisma.$transaction` com `SELECT ... FOR UPDATE` ordenando os produtos por ID para evitar furos de estoque e deadlocks, somados a suporte a `Idempotency-Key`. Consultas analíticas pesadas como rankings de vendedores rodam em SQL nativo (`$queryRaw`) para eliminar N+1, e o tratamento global de erros normaliza exceções do Prisma e do Multer sem vazar detalhes internos em produção."
