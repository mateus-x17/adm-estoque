# 06 — Gargalos, Limitações e Possíveis Melhorias

> **Regra de ouro em entrevistas:** Nunca finja que seu sistema não tem limitações — entrevistadores experientes percebem imediatamente quando o candidato mascara problemas. O que demonstra senioridade é saber **quais limitações existem no código atual**, **por que são aceitáveis no contexto presente**, **quais alternativas existem** e **qual o caminho concreto de evolução**.

Este documento divide a análise crítica em três blocos claros, 100% comprovados pela inspeção do código-fonte do **Estoque.OS**:
1. **Problemas e débitos efetivamente identificados no código atual**;
2. **Riscos que surgem conforme a escala aumenta**;
3. **Melhorias futuras interessantes, mas desnecessárias no estágio atual**.

---

## Fórmula de 4 Passos para Defender Qualquer Limitação na Entrevista

Sempre que um entrevistador apontar um gargalo ou ausência:
1. **Reconhecer sem defensividade:** *"Sim, esse é um ponto real na implementação atual..."*
2. **Contextualizar o porquê:** *"...essa escolha foi aceita neste estágio porque o volume/infraestrutura atual..."*
3. **Demonstrar domínio das alternativas:** *"Em produção de maior porte, as abordagens padrão são X e Y..."*
4. **Apresentar o caminho concreto de evolução:** *"Se eu fosse resolver isso amanhã, o passo exato seria Z."*

---

## Bloco A — Problemas e Débitos Efetivamente Identificados no Código Atual

### A1. Performance e Experiência de Uso

1. **Atraso fixo de `1000 ms` antes de cada requisição em `apiClient.js` (`frontend/src/services/api/apiClient.js`):**
   - **O que existe no código:** a função `executeRequest` executa `await delay(1000)` **antes** de chamar `fetchCallback()`, adicionando 1 segundo artificial em toda requisição mesmo quando o servidor no Render já está quente e respondendo rápido.
   - **Contexto:** foi implementado com a intenção de dar tempo ao usuário de ver o aviso de *cold-start* do plano gratuito do Render.
   - **Caminho de evolução:** disparar `fetchCallback()` imediatamente e agendar um `setTimeout(() => showServerToast(...), 1000)` que só exibe o aviso se a requisição realmente ultrapassar 1 segundo (cancelando o timer com `clearTimeout` no `finally`).

2. **Bypass de paginação via `limit="all"` (`DESEMPENHO-01` / `DESEMPENHO-03`):**
   - **O que existe no código:** `orderService.js` (`listOrdersPaginated`), `movementService.js` (`listMovementsPaginated`) e `productService.js` (`listProductsPaginated`) impõem teto de `100` itens por página, **exceto** quando `limit === "all"`, que zera `take` e retorna a coleção inteira (usado hoje pelo gráfico mensal do dashboard).
   - **Impacto:** com crescimento do histórico de movimentações, carregar todos os registros de uma vez pressiona memória do Node, banda do Neon e renderização do navegador.
   - **Caminho de evolução:** criar endpoint agregado `GET /movements/flow-summary` usando `DATE_TRUNC('month', data)` + `SUM(...)` no PostgreSQL e remover a opção `limit="all"` das listagens paginadas.

3. **Inserções e updates sequenciais em loop dentro da transação de `createOrder` (`backend/src/services/orderService.js`, linhas 329–358):**
   - **O que existe no código:** após adquirir `FOR UPDATE`, `createOrder` executa três loops `for ... await` sequenciais (um para `tx.itemPedido.create`, um para `tx.produto.update` e um para `tx.movimento.create`). Em um carrinho de 10 itens, são ~30 round-trips sequenciais ao Neon mantendo o lock `FOR UPDATE` aberto.
   - **Contexto:** aceitável para carrinhos pequenos de balcão (1 a 5 itens), mas ineficiente para pedidos atacadistas com dezenas de SKUs.
   - **Caminho de evolução:** substituir os loops de criação por `tx.itemPedido.createMany` e `tx.movimento.createMany`, e consolidar a atualização de saldos em um único `UPDATE "Produto" ... FROM (VALUES ...)`, reduzindo drasticamente o tempo de retenção do lock.

4. **Bundle JS único de `1.020,48 kB` (`284,61 kB` gzip) no Frontend (`DESEMPENHO-08`):**
   - **O que existe no código:** as páginas e bibliotecas pesadas (`Recharts`, `Framer Motion`, modais PDF) são empacotadas no bundle principal sem *code splitting* por rota.
   - **Caminho de evolução:** aplicar `React.lazy()` + `<Suspense>` nas rotas administrativas/relatórios e `manualChunks` no `vite.config.js`.

5. **Chamadas `fetch()` diretas residuais em `EditarItem.jsx` (`TELA-02`):**
   - **O que existe no código:** restam 2 chamadas `fetch()` fora do `apiClient.js`, que não herdam automaticamente o interceptor global de `401` e o cabeçalho `X-Loja-Id`.
   - **Caminho de evolução:** migrar ambas para `products.api.js` / `apiClient.js`.

6. **Novo benchmark HTTP pós-otimizações ainda `NÃO MEDIDO`:**
   - **O que existe:** há medição real da baseline pré-otimização (`3.117,9 ms` em 08/11/2026) e verificação E2E `7/7`, mas ainda não foi executado um segundo benchmark de carga documentado após as otimizações de `$queryRaw`, índices e `userCache`.
   - **Caminho de evolução:** rodar script reproduzível com `autocannon` ou `k6` e registrar métricas p50/p95/p99 antes/depois.

---

### A2. Segurança, Dados e Confiabilidade

7. **JWT armazenado em `localStorage` no Frontend (`ACESSO-04`):**
   - **O que existe no código:** `apiClient.js` lê `localStorage.getItem("auth-token")`. Embora React escape renderizações por padrão e os 4 geradores PDF usem `escapeHtml`, qualquer vulnerabilidade XSS futura conseguiria ler o token no `localStorage`.
   - **Contexto:** escolha pragmática devido a frontend (Vercel) e backend (Render) estarem em domínios distintos (onde cookies cross-site sofrem restrições).
   - **Caminho de evolução:** sob domínio unificado (`app.dominio.com` e `api.dominio.com`), migrar para cookies `HttpOnly; Secure; SameSite=Lax` com *Access Token* curto + *Refresh Token* rotativo.

8. **Janela de mídia órfã no Cloudinary se a transação de banco falhar após o upload:**
   - **O que existe no código:** nos fluxos com foto/comprovante (`POST /products`, `POST /orders`), o upload para o Cloudinary ocorre antes da gravação no PostgreSQL. Se o upload tiver sucesso, mas a transação SQL falhar (ex.: estoque insuficiente), a mídia já enviada pode permanecer órfã no Cloudinary.
   - **Caminho de evolução:** adicionar compensação `deleteFromCloudinary(uploadedUrl)` no bloco `catch` do controller quando o banco falhar, ou evoluir para *Direct-to-Cloudinary Signed Uploads* com job periódico de limpeza.

9. **Validação manual sem schema estrito (Zod) e ausência de `@db.VarChar` no Prisma (`ENTRADA-01`):**
   - **O que existe no código:** `validationMiddleware.js` valida campos obrigatórios, e-mail e números positivos, enquanto o `schema.prisma` usa `String` (mapeado para `TEXT` ilimitado no PostgreSQL) sem `@db.VarChar(N)`.
   - **Caminho de evolução:** adicionar limites `@db.VarChar` no schema e adotar **Zod** (com `.strict()`) para validação declarativa de contratos em todas as rotas.

10. **Ausência de CI/CD automatizado e testes E2E de browser (`QUALIDADE-01`):**
    - **O que existe:** há suíte E2E real de API (`multitenant_audit.test.mjs`, `7/7` passando contra Postgres real) e `ESLint` zerado localmente, mas não existe workflow no GitHub Actions nem testes de interface com Playwright.
    - **Caminho de evolução:** configurar GitHub Actions rodando `ESLint`, build Vite e testes de API/Playwright em cada Pull Request.

---

## Bloco B — Riscos que Aparecem Conforme a Escala Cresce

Estes **não são bugs hoje** (em instância única com volume de PMEs), mas tornam-se gargalos reais com crescimento de tráfego ou clientes:

| Risco de Escala | Onde ocorre no código atual | Por que quebra em alta escala | Evolução necessária |
|---|---|---|---|
| **Estado em memória local (`OPERACAO-06`)** | `userCache` (`authMiddleware.js`), `namesCacheByScope`, `orderIdempotencyStore` (`orderService.js`), `idempotencyStore`/`recentOperations` (`productService.js`) e `express-rate-limit` | Ao subir **2+ instâncias** atrás de Load Balancer, a invalidação de sessão/suspensão na Instância A não reflete na Instância B, retries com `Idempotency-Key` podem cair em outra réplica e o rate limit se multiplica por `N`. | Externalizar cache de sessão, idempotência (`SET NX EX`) e store do rate limit (`rate-limit-redis`) para **Redis** compartilhado. |
| **Upload síncrono passando pelo disco do servidor (`DESEMPENHO-07`)** | `multerConfig.js` (`diskStorage`) -> `cloudinaryConfig.js` (`uploadToCloudinary`) -> `fs.unlink` | Sob dezenas de uploads simultâneos, consome I/O de disco local, banda do backend e sockets abertos por até 10s. | Adotar *Direct-to-Cloudinary Signed Uploads* (backend só assina credencial temporária com a pasta do tenant; browser envia direto à CDN). |
| **CPU do Event Loop em `bcryptjs` e `ExcelJS`** | `authService.js`/`userService.js` (`bcryptjs` JS puro) e `productSpreadsheetService.js` (`ExcelJS` até 5.000 linhas) | Picos simultâneos de login ou múltiplas importações de 5.000 linhas ao mesmo tempo elevam latência de cauda no processo Node único. | Trocar `bcryptjs` por `bcrypt` nativo ou `argon2` (thread pool `libuv`) e mover importações gigantes para `worker_threads` ou fila com worker (BullMQ/RabbitMQ). |
| **Paginação `OFFSET` e buscas `ILIKE '%termo%'`** | `listProductsPaginated`, `listOrdersPaginated`, `listMovementsPaginated` (`skip`/`take` + `contains`) | Em milhões de registros, `OFFSET` alto força o PostgreSQL a descartar muitas linhas e `contains` com coringa à esquerda não aproveita índice B-Tree. | Migrar para *Keyset/Cursor Pagination* `(createdAt, id)` + índices `GIN`/`pg_trgm` para busca textual + particionamento por data/`organizacaoId`. |
| **Contenção de `FOR UPDATE` em produtos "campeões de venda"** | `orderService.js` e `productService.js` | Se centenas de terminais venderem o **mesmo produto** simultaneamente no mesmo segundo, o lock pessimista serializa todas as transações naquela linha. | Reduzir tempo dentro da transação (batching `createMany`), usar atualização condicional atômica (`UPDATE ... SET quantidade = quantidade - $1 WHERE id = $2 AND quantidade >= $1`) ou fila de reserva por SKU em cenários extremos. |
| **Ponto único de falha e cold-start no Render gratuito** | Instância única no Render | Hibernação após inatividade e indisponibilidade durante reinicializações são inaceitáveis para SLA comercial 24/7. | Migrar para instâncias *always-on* com 2+ réplicas atrás de Load Balancer, Redis compartilhado e monitoramento externo com alertas. |

---

## Bloco C — Melhorias Futuras Interessantes, mas Desnecessárias Hoje

Demonstrar que você sabe **o que NÃO construir agora** é sinal forte de maturidade técnica:

- **Microsserviços:** quebraria a atomicidade ACID simples do pedido multi-item e adicionaria custos de sistemas distribuídos sem justificativa de time ou escala atual.
- **Apache Kafka:** *over-engineering* completo para um ERP/PDV desse porte; mesmo quando surgir necessidade assíncrona (notas fiscais, importações >50k linhas, e-mails), **BullMQ/RabbitMQ** resolve com muito menos custo operacional.
- **Kubernetes / Service Mesh:** um monólito modular bem estruturado roda muito melhor em PaaS (Render/Railway/Fly.io) ou ECS/Cloud Run com Docker antes de cogitar K8s.
- **Sharding de PostgreSQL:** índices compostos, remoção de `limit=all`, cursor pagination, particionamento por data e Read Replicas resolvem dezenas de milhões de movimentações antes de qualquer sharding.
- **Evoluções comerciais de produto:** emissão fiscal nativa (NFC-e / NF-e / SAT), cobrança SaaS recorrente (Stripe / Asaas) e leitor de código de barras (SKU/EAN).

---

## Exemplos Prontos de Como Responder Quando o Entrevistador Aponta uma Limitação

### Cenário 1: *"Seu cache de autenticação e sua idempotência estão em `Map` em memória. Isso não quebra se escalar o backend?"*
> "Sim, quebra se rodarmos em 2 ou mais instâncias — e essa limitação está mapeada de forma consciente. Hoje a aplicação roda em instância única no Render, então o `Map` em memória com TTL e invalidação imediata nas escritas resolve o gargalo real (~140 ms de latência WAN até o Neon) sem adicionar custo nem mais um salto de rede. Antes de subir uma segunda réplica atrás de um Load Balancer, o pré-requisito arquitetural obrigatório é mover `userCache`, `orderIdempotencyStore`, `idempotencyStore` e o store do `express-rate-limit` para um **Redis** compartilhado."

### Cenário 2: *"Eu vi que `listMovementsPaginated` aceita `limit=all` e que `apiClient.js` tem um `delay(1000)` fixo. Por que isso está lá?"*
> "Você achou dois débitos reais que eu já identifiquei na minha própria auditoria. O `delay(1000)` no `apiClient.js` nasceu para exibir o aviso de cold-start do plano gratuito do Render, mas na prática adiciona 1 segundo em requisições que já seriam rápidas — a correção cirúrgica é disparar o `fetch` imediatamente e usar `setTimeout(..., 1000)` apenas para mostrar o toast se a resposta demorar. Já o `limit=all` ficou para alimentar o gráfico mensal do dashboard, mas é um risco conforme o volume cresce; a evolução correta é criar um endpoint agregado `GET /movements/flow-summary` usando `DATE_TRUNC` + `SUM` no PostgreSQL e remover `limit=all` de vez."

### Cenário 3: *"Você guarda JWT no `localStorage`. Não tem risco de XSS?"*
> "Tem sim — se houver XSS na SPA, um script consegue ler `localStorage`. Eu escolhi `localStorage` inicialmente porque o frontend fica na Vercel e a API no Render em domínios separados, onde cookies cross-site (`SameSite=None`) têm atrito crescente nos navegadores. Hoje mitigo o risco com o escape nativo do React, `escapeHtml` em todos os 4 geradores de PDF A4, `sanitizeSafeUrl` bloqueando `javascript:`/`data:` e expiração de 8h no JWT. Em um ambiente comercial sob domínio próprio unificado (`app.` e `api.`), a evolução certa é migrar para cookies `HttpOnly; Secure; SameSite=Lax` com *Access Token* curto e *Refresh Token* rotativo."
