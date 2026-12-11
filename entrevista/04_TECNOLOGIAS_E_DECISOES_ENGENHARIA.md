# 04 — Justificativa das Tecnologias e Decisões de Engenharia

> **Objetivo desta etapa:** Fornecer argumentos reais de Engenharia de Software (e não definições genéricas de documentação) para defender cada tecnologia presente no **Estoque.OS** — e explicar com clareza e honestidade por que tecnologias populares que *não* foram usadas ficaram de fora ou em quais cenários fariam sentido no futuro.

---

## 1. Backend e Runtime

### Node.js (ES Modules) — Event Loop e Operações I/O
- **Está no projeto?** Sim, em todo o backend (`backend/src`, ES Modules nativos).
- **Como justificar na entrevista:**
  > "O perfil de carga do Estoque.OS é majoritariamente **I/O-bound**: consultas ao PostgreSQL remoto no Neon, uploads HTTPS ao Cloudinary, parsing de requisições REST e leituras de arquivos temporários. O modelo de Event Loop não bloqueante do Node.js lida com dezenas de requisições de rede concorrentes sem pagar o custo de memória de uma thread por conexão, além de compartilhar JavaScript entre frontend e backend, facilitando padronização de utilitários e manutenção."
- **Ponto de atenção técnico (mostra domínio real do Event Loop):**
  - Existem dois pontos potencialmente *CPU-bound* no código atual:
    1. **`bcryptjs` (custo 10)** em `authService.js` e `userService.js`: diferente do pacote nativo `bcrypt` em C++ (que delega o hashing para o thread pool da `libuv`), o `bcryptjs` roda em JavaScript puro (fatiado assincronamente na thread principal). Por isso, o custo foi mantido em `10` e as rotas `/auth/login` e `/auth/register` são protegidas por rate limiters estritos (`25/15min` e `15/1h`), além de ser fácil migrar para `bcrypt` nativo (ou `argon2`) se o volume de logins por segundo escalar.
    2. **`ExcelJS` (`productSpreadsheetService.js`)**: parsing e geração de planilhas `.xlsx`/`.csv` consome CPU e memória; por isso foi imposto um teto explícito de `2 MB` e `5.000` linhas (`MAX_IMPORT_ROWS`) para impedir travamento do Event Loop e estouro de heap.

### Express 5 (`express@5.2.1`) vs. Fastify
- **Está no projeto?** **Express 5** sim; **Fastify não**.
- **Como justificar na entrevista:**
  > "Escolhi **Express 5** pela simplicidade do pipeline de middlewares, integração direta e sem atrito com `helmet`, `cors`, `express-rate-limit` e `multer`, e porque a versão 5 já resolve a maior dor histórica do Express 4: propagação nativa de Promises rejeitadas em handlers `async` direto para o `errorHandler.js`."
- **Express vs. Fastify (comparação honesta):**
  > "O Fastify tem vantagens reais quando o gargalo está no roteamento/serialização JSON (`fast-json-stringify`) ou quando se quer validação por JSON Schema compilada (Ajv) e Pino embutidos de fábrica. No Estoque.OS, o gargalo de latência não era o overhead de sub-milissegundo do Express, mas sim os **~140 ms de latência WAN até o PostgreSQL Neon** e queries N+1 em relatórios. Investir em `$queryRaw`, índices compostos e `userCache` entregou ordens de grandeza mais ganho do que trocar de framework HTTP. Em um API Gateway ou microserviço de altíssimo throughput focado em JSON pesado, Fastify seria minha primeira opção."

### Prisma ORM (`6.16.2`) + SQL Nativo (`$queryRaw`) Híbrido
- **Está no projeto?** Sim (`backend/src/config/prismaClient.js`, singleton compartilhado).
- **Como justificar na entrevista:**
  > "Eu usei o Prisma de forma pragmática, não dogmática. Para 80% da aplicação (CRUDs, relações, migrações versionadas — 9 migrations no repositório — e transações legíveis), o Prisma acelera muito o desenvolvimento e evita SQL Injection por padrão. Nos 20% críticos onde o ORM não alcança ou gera sobrecarga — como lock pessimista `SELECT ... FOR UPDATE` ordenado por ID, `FOR UPDATE OF p` em join, e agregações pesadas de ranking, fornecedores e patrimônio — eu desço conscientemente para **`$queryRaw` parametrizado (`Prisma.sql`)**, mantendo a mesma segurança contra SQL Injection com a performance do SQL nativo."

### Validação de Entrada (`validationMiddleware.js` + `sanitizers.js`)
- **Está no projeto?** Sim — middleware customizado leve (`validateRequest`) + utilitários de sanitização (`sanitizeSafeUrl`, `sanitizeSpreadsheetCell`, `parseBooleanFlag`, `removeLocalUploadIfSafe`), **sem** Zod/Joi.
- **Como justificar com maturidade:**
  > "O `validateRequest` resolve de forma enxuta campos obrigatórios, formato de e-mail e valores numéricos não negativos antes do controller, enquanto cada service faz o mapeamento explícito dos campos gravados (impedindo *mass assignment*, como bloquear alteração de `role` em `PUT /users/me`). Em uma evolução com mais devs no time, substituir esse middleware manual por **Zod** (com `.strict()`) traria validação declarativa de contratos mais rigorosa e documentação automática de schemas."

---

## 2. Cache, Locks e Desempenho

### Cache em Memória (`Map` com TTL + Invalidação Ativa) vs. Redis
- **Está no projeto?**
  - **Cache em memória (`Map`):** **Sim**, implementado em:
    1. `userCache` (`authMiddleware.js`, TTL `60s`, limpeza periódica a cada `30s` com `.unref()`): elimina uma consulta ao Neon a cada requisição autenticada (~`140 ms` economizados em cache hit).
    2. `namesCacheByScope` (TTL `30s`): acelera listagens auxiliares de nomes por escopo.
    3. `orderIdempotencyStore` / `idempotencyStore` (TTL `10 min`) e `recentOperations` (debounce `1,2s`): proteção contra duplicidade e clique duplo.
    4. **Invalidação ativa em escrita:** toda alteração de usuário, suspensão (`SUSPENSO`), férias (`FERIAS`), transferência de loja, demissão ou inativação de filial chama `invalidateUserCache(...)` imediatamente, impedindo janela de acesso indevido durante o TTL de 60s.
  - **Redis:** **Não está implementado.**
- **Como justificar por que NÃO usou Redis agora — e quando passaria a usar:**
  > "Como o backend roda hoje em **instância única** no Render, um `Map` em memória com TTL, limpeza periódica (`.unref()`) e invalidação imediata nas escritas resolve o gargalo real (~140 ms de ida ao Neon) com zero custo adicional e zero salto de rede extra. Subir um Redis externo em nuvem para instância única adicionaria mais uma chamada WAN por requisição e mais um ponto de falha sem benefício proporcional.
  >
  > O ponto de virada é totalmente claro: **no momento em que o backend escalar horizontalmente para 2 ou mais instâncias atrás de um Load Balancer**, estado em memória local quebra — invalidar o `userCache` na Instância A não invalidaria na Instância B, um retry com `Idempotency-Key` caindo em outra réplica duplicaria o pedido, e o rate limit se multiplicaria pelo número de instâncias. Nesse cenário, Redis deixa de ser opcional e passa a centralizar **cache-aside/invalidação, chaves de idempotência (`SET NX EX`) e store do rate limiter (`rate-limit-redis`)**."

### Rate Limiting em 3 Níveis (com `trust proxy`)
- **Está no projeto?** Sim (`express-rate-limit` em memória):
  - Global (`index.js`): `400 req / 15 min / IP`;
  - Login (`authRoutes.js`): `25 req / 15 min / IP`;
  - Cadastro de organização (`authRoutes.js`): `15 req / 1 h / IP`.
  - Combinado com `app.set("trust proxy", 1)` para ler o IP real do cliente (`X-Forwarded-For`) atrás do proxy reverso do Render.
- **Evolução para multi-instância:** acoplar `rate-limit-redis` quando houver 2+ réplicas.

### Sessões Distribuídas
- **Está no projeto?** **Não.** A autenticação usa JWT (`HS256`, `8h`) validado no `authMiddleware` contra `userCache` / PostgreSQL (modelo híbrido: token stateless transportando identidade + checagem de estado funcional ativo no servidor com cache de 60s e invalidação instantânea).
- **Destaque positivo:** diferente de um JWT 100% puro que não consegue bloquear um usuário suspenso antes de o token expirar, o `Estoque.OS` **consegue bloquear instantaneamente** um colaborador demitido, suspenso ou em férias graças à consulta validada + `invalidateUserCache`.

---

## 3. Processamento Assíncrono (O que Existe vs. Filas e Workers)

- **Está no projeto?**
  - **Filas externas (RabbitMQ, Kafka, BullMQ/SQS) e Workers separados:** **Não.**
  - **O que existe:** I/O assíncrono no Event Loop dentro do ciclo HTTP + rotinas internas de limpeza de memória (`setInterval(...).unref()`).
- **Por que manter o fluxo síncrono faz sentido hoje:**
  > "No caso de uso principal de um PDV/estoque — fechar uma venda no balcão ou estornar um pedido — o operador precisa de resposta imediata confirmando se havia saldo suficiente para entregar a mercadoria e imprimir o recibo na hora. E a importação de planilhas já tem teto seguro (`5.000` linhas / `2 MB`) com validação prévia em memória (`preview`). Colocar RabbitMQ ou Kafka apenas para operações que precisam responder na hora adicionaria complexidade operacional desnecessária."
- **Quando faria sentido retirar operações do ciclo HTTP com Workers + Filas:**
  1. **Importações massivas** (50 mil+ linhas) -> API recebe o arquivo, salva no storage, enfileira job e devolve `202 Accepted` com acompanhamento de progresso.
  2. **Emissão fiscal externa (NFC-e / NF-e / SEFAZ)** -> webservices governamentais têm latência imprevisível e instabilidade; precisa de fila com *retry + backoff exponencial + jitter* e **Dead Letter Queue (DLQ)**.
  3. **Envio de e-mails transacionais / relatórios agendados** -> não precisa bloquear resposta HTTP do usuário.
  4. **Uploads pesados de imagem** -> preferencialmente migrando primeiro para *Direct-to-Cloudinary Signed Uploads* (browser envia direto à CDN).
- **RabbitMQ vs. Kafka (se perguntado na entrevista):**
  - **RabbitMQ (ou BullMQ sobre Redis):** seria a primeira escolha para o Estoque.OS, pois o padrão futuro é **work queue orientada a tarefas** (jobs de planilha, nota fiscal, e-mail) com `ACK`, *retry*, *DLQ* e **idempotência** no consumidor (chave única gravada em banco para garantir efeito *at-least-once* seguro).
  - **Kafka:** só se justificaria numa escala muito maior de plataforma orientada a eventos (*event streaming* de altíssimo throughput com log imutável, retenção longa e múltiplos consumidores independentes como BI em tempo real, antifraude e ERP corporativo consumindo o mesmo stream de vendas).

---

## 4. Arquitetura: Monólito Modular vs. Microsserviços

- **O que está implementado:** **Monólito Modular** (8 módulos de domínio coesos: `auth`, `stores`, `users`, `products`, `categories`, `suppliers`, `orders`, `movements`).
- **Como defender essa decisão com autoridade:**
  > "Escolher **monólito modular** no Estoque.OS foi uma decisão arquitetural deliberada, não uma limitação. Quase toda operação crítica do sistema exige consistência transacional forte entre múltiplos domínios: fechar um pedido envolve `Loja`, `Fornecedor`, trava `Produto`, grava `Pedido`, `ItemPedido` e `Movimento` na mesma transação ACID do PostgreSQL. Quebrar isso em microsserviços cedo demais exigiria transações distribuídas (Saga/Outbox), consistência eventual, API Gateway, Service Discovery e monitoramento distribuído sem haver múltiplos times ou gargalos independentes que justificassem esse custo. Mantendo os domínios bem isolados por módulo (`routes -> controllers -> services`), eu tenho simplicidade operacional hoje e fronteiras claras caso algum módulo — como um futuro motor fiscal ou worker de BI — precise ser extraído para serviço separado."

### O que NÃO foi usado em Arquitetura (e quando faria sentido)
- **API Gateway dedicado / Service Discovery:** desnecessários em um monólito modular servido atrás do proxy do Render; entram apenas quando existirem múltiplos serviços independentes ou réplicas elásticas em Kubernetes/ECS.
- **Distributed Tracing (OpenTelemetry/Jaeger) e Métricas (Prometheus/Grafana):** hoje a observabilidade é coberta por **Pino JSON estruturado + Correlation ID (`X-Request-Id`) + `durationMs` + healthchecks (`/`, `/test-db`)**. OpenTelemetry/Prometheus e alertas (Sentry/Datadog) entram quando o volume de produção exigir dashboards de latência p95/p99 e alertas automáticos.

---

## 5. Infraestrutura, Confiabilidade e Frontend

| Tecnologia / Prática | Status no Projeto | Justificativa / Quando Adotar |
|---|---|---|
| **Deploy Cloud Desacoplado (Vercel + Render + NeonDB + Cloudinary)** | **Implementado** e ativo em produção. | Separa entrega estática em CDN global (Vercel), execução da API (Render), banco gerenciado com PgBouncer (Neon `-pooler`) e mídia em CDN (Cloudinary), mantendo custo inicial enxuto. |
| **Health Checks (`GET /` e `GET /test-db`)** | **Implementado** em `index.js`. | `/` valida liveness rápida do processo; `/test-db` executa `SELECT NOW()` no PostgreSQL para checar conectividade sem vazar `details` em produção. |
| **Logs Estruturados (`Pino`) + Correlation ID (`X-Request-Id`)** | **Implementado** em `logger.js`, `requestLogger.js` e `errorHandler.js`. | `pino-pretty` colorido em dev e JSON puro em produção; cada requisição recebe UUID v4 no header `X-Request-Id` e registra método, rota, status, `durationMs` e usuário autenticado, permitindo rastrear erros de ponta a ponta. |
| **Graceful Shutdown (`SIGTERM`/`SIGINT`)** | **Implementado** em `index.js`. | Fecha o servidor HTTP para novas requisições, conclui as em andamento, executa `prisma.$disconnect()` e usa timeout de contingência de `10s` (`.unref()`), evitando conexões órfãs no Neon durante deploys. |
| **ExcelJS (`.xlsx`/`.csv`) + PDF A4 no Frontend** | **Implementado** (`productSpreadsheetService.js` + 4 modais PDF). | Evita subir serviço Python só para planilhas e evita custo/RAM de Puppeteer/Headless Chrome no servidor para PDFs — mantendo tudo leve e protegido contra Formula Injection e XSS (`escapeHtml`). |
| **Testes Automatizados (`multitenant_audit.test.mjs`)** | **Implementado** (`7/7` cenários E2E reais + verificação de sanitizadores + `ESLint` zerado). | Valida na prática, contra API + PostgreSQL Neon reais, o que mais importa num SaaS multi-tenant: isolamento cross-tenant (`404`) e restrições de RBAC (`403`). |
| **Docker (`Dockerfile` / `docker-compose`)** | **Não implementado.** | Útil como próximo passo para garantir paridade total de ambiente local (Node + PostgreSQL local) e facilitar onboarding de novos devs ou deploy em ECS/Cloud Run. |
| **CI/CD (GitHub Actions)** | **Não implementado.** | Evolução de altíssimo retorno: rodar `ESLint`, build Vite e suíte E2E contra banco efêmero automaticamente em todo PR antes do deploy. |
| **Load Balancer / Failover Multi-Instância** | **Delegado à plataforma** (Vercel/Render; instância única no backend). | Suficiente no estágio atual; antes de escalar para 2+ instâncias atrás de Load Balancer, é obrigatório externalizar cache/idempotência/rate-limit para Redis. |
| **Frontend (React 19 + Vite 7 + Zustand 5 + Tailwind 3 + Recharts + Framer Motion)** | **Implementado** (`81` arquivos, tema Claro/Escuro persistido, 100% modais customizados). | Vite entrega build/DX rápidos; Zustand substitui Redux com baixo boilerplate e sem cascata de re-renders para gerenciar auth, usuário, tema e `selectedLojaId` do multi-tenant; Tailwind garante consistência visual responsiva. |
