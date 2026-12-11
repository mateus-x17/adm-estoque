# 03 — Banco de Dados e Modelagem

> **Objetivo desta etapa:** Demonstrar domínio profundo de modelagem relacional, precisão monetária, integridade histórica, controle de concorrência, indexação composta e otimização de consultas no **PostgreSQL (Neon) + Prisma ORM**, separando claramente o que já está implementado do que seria evolução para escalas maiores.

---

## 1. Modelo de Dados, Entidades e Cardinalidades (`backend/prisma/schema.prisma`)

O **Estoque.OS** persiste seus dados em **PostgreSQL gerenciado no NeonDB** (via endpoint `-pooler` com PgBouncer), modelado em **10 tabelas principais**, **4 enums** (`Role`, `MovimentoTipo`, `PedidoStatus`, `SituacaoFuncionario`) e **9 migrações SQL versionadas**.

### Mapa de Relacionamentos e Cardinalidades (Em Texto com Setas)

```text
Organizacao (1) -> (N) Loja                 [onDelete: Cascade]
Organizacao (1) -> (N) Usuario              [onDelete: Cascade]
Organizacao (1) -> (N) RegistroDesligamento [onDelete: Cascade]
Organizacao (1) -> (N) Categoria            [onDelete: Cascade]
Organizacao (1) -> (N) Fornecedor           [onDelete: Cascade]
Organizacao (1) -> (N) Produto              [onDelete: Cascade]
Organizacao (1) -> (N) Pedido               [onDelete: Cascade]
Organizacao (1) -> (N) Movimento            [onDelete: Cascade]

Loja (1) -> (N) Usuario                     [onDelete: SetNull | lojaId opcional para ADMIN de rede]
Loja (1) -> (N) Categoria                   [onDelete: Cascade]
Loja (1) -> (N) Fornecedor                  [onDelete: Cascade]
Loja (1) -> (N) Produto                     [onDelete: Cascade]
Loja (1) -> (N) Pedido                      [onDelete: Cascade]
Loja (1) -> (N) Movimento                   [onDelete: Cascade]

Categoria (1)  -> (N) Produto               [categoriaId opcional]
Fornecedor (1) -> (N) Produto               [fornecedorId opcional]
Fornecedor (1) -> (N) Pedido                [fornecedorId opcional, onDelete: SetNull]

Pedido (1)  -> (N) ItemPedido               [onDelete: Cascade]
Pedido (1)  -> (N) Movimento                [onDelete: SetNull | ajustes unitários têm pedidoId = null]
Produto (1) -> (N) ItemPedido               [integridade protegida por Soft Delete automático no service]
Produto (1) -> (N) Movimento                [integridade protegida por Soft Delete automático no service]

Usuario (1) -> (N) Pedido                   [onDelete: SetNull + colunas de snapshot do vendedor]
Usuario (1) -> (N) Movimento                [onDelete: SetNull + colunas de snapshot do vendedor]
```

### Inventário Completo das 10 Tabelas

| Tabela | PK | Relacionamentos e Constraints Chave | Observações de Engenharia |
|---|---|---|---|
| `Organizacao` | `id` (`Int` autoincrement) | `slug @unique`; 1:N para todas as demais entidades | Raiz do isolamento multi-tenant. Campo `ativo` permite bloqueio global da conta corporativa. |
| `Loja` | `id` (`Int` autoincrement) | `@@unique([organizacaoId, slug])`; 1:N para equipe, catálogo, pedidos e movimentos | Permite slugs iguais em empresas distintas (`matriz`). Trava de negócio impede inativar/excluir a última loja ativa. |
| `Usuario` | `id` (`Int` autoincrement) | `@@unique([organizacaoId, email])`, `matricula @unique`; N:1 `Organizacao`, N:1 opcional `Loja` (`onDelete: SetNull`) | Mesmo e-mail pode existir em organizações distintas (suporta seletor multi-org no login). Guarda `situacao` (`ATIVO`/`SUSPENSO`/`FERIAS`), `role` e `dataAdmissao`. Exclusão é física (demissão). |
| `RegistroDesligamento` | `id` (`Int` autoincrement) | `@@unique([organizacaoId, vendedorRefId])`; N:1 `Organizacao` | Dossiê permanente de ex-colaboradores (mesmo com `0` vendas), viabilizando filtro `DESLIGADO` e reemissão de PDF mensal por matrícula/ID antigo. |
| `Categoria` | `id` (`Int` autoincrement) | `@@unique([lojaId, nome])`; N:1 `Organizacao`, N:1 `Loja`; 1:N `Produto` | Unicidade por filial (duas lojas podem ter categoria "Bebidas"). Possui `ativo` para Soft Delete inteligente. |
| `Fornecedor` | `id` (`Int` autoincrement) | N:1 `Organizacao`, N:1 `Loja`; 1:N `Produto`, 1:N `Pedido` | Possui `ativo` para Soft Delete e entra em agregações SQL de giro de mercadorias (`/suppliers/stats`). |
| `Produto` | `id` (`Int` autoincrement) | N:1 `Organizacao`, N:1 `Loja`, N:1 opcional `Categoria` e `Fornecedor`; 1:N `ItemPedido` e `Movimento` | `preco` em `Decimal(10, 2)`, `quantidade` inteira (`default(0)`), `ativo` para Soft Delete automático quando possui histórico. |
| `Pedido` | `id` (`Int` autoincrement) | `@@unique([organizacaoId, codigo])`; 1:N `ItemPedido`, 1:N `Movimento`; N:1 opcional `Usuario` (`onDelete: SetNull`) e `Fornecedor` (`onDelete: SetNull`) | Documento comercial completo (`tipo`, `status`, `valorTotal Decimal(10,2)`, pagamento, comprovante, recebedor, auditoria de cancelamento e **6 colunas de snapshot do vendedor**). |
| `ItemPedido` | `id` (`Int` autoincrement) | N:1 `Pedido` (`onDelete: Cascade`), N:1 `Produto` | **Desnormalização intencional:** congela `produtoNomeSnapshot`, `precoUnitario Decimal(10,2)` e `subtotal Decimal(10,2)` no instante da transação. |
| `Movimento` | `id` (`Int` autoincrement) | N:1 `Produto`, N:1 `Organizacao`, N:1 `Loja`, N:1 opcional `Pedido` e `Usuario` (`onDelete: SetNull`) | **Livro-razão (ledger) unificado** de vendas, reposições, ajustes unitários e estornos (`estorno: Boolean`), também com `Decimal(10,2)` e **6 colunas de snapshot do vendedor**. |

---

## 2. Normalização vs. Desnormalização Intencional

O modelo segue a **3ª Forma Normal (3FN)** nas entidades cadastrais (`Organizacao`, `Loja`, `Usuario`, `Categoria`, `Fornecedor`, `Produto`), evitando duplicação de atributos cadastrais, mas introduz **três desnormalizações intencionais** motivadas por integridade contábil e performance multi-tenant:

1. **Replicação de `organizacaoId` nas tabelas operacionais (`Categoria`, `Fornecedor`, `Produto`, `Pedido`, `Movimento`):**
   - *Por quê:* embora toda entidade pertença a uma `Loja` (que já tem `organizacaoId`), manter `organizacaoId` diretamente na tabela elimina `JOIN "Loja"` obrigatório em toda query multi-tenant, possibilita índices compostos começando por `organizacaoId` para o modo `"Todas as Lojas"` do `ADMIN`, e reforça a barreira de isolamento lógico.
2. **Snapshots congelados de Produto e Vendedor (`ItemPedido`, `Pedido` e `Movimento`):**
   - `ItemPedido` congela `produtoNomeSnapshot`, `precoUnitario` e `subtotal`.
   - `Pedido` e `Movimento` congelam `vendedorRefId`, `vendedorNomeSnapshot`, `vendedorEmailSnapshot`, `vendedorMatriculaSnapshot`, `vendedorDataAdmissaoSnapshot` e `vendedorDataDesligamentoSnapshot`.
   - *Por quê:* eventos financeiros são fatos históricos imutáveis. Reajustar um produto, renomear um item ou demitir fisicamente um vendedor jamais pode distorcer o faturamento passado ou quebrar rankings históricos.
3. **Livro-razão `Movimento` em paralelo a `Pedido` + `ItemPedido`:**
   - *Por quê:* `Pedido` representa a operação comercial completa (pagamento, comprovante, cliente, status de cancelamento), enquanto `Movimento` consolida num único extrato cronológico tanto itens de pedidos quanto ajustes unitários (`POST /products/:id/adjust`) e estornos compensatórios (`estorno = true`), simplificando auditoria de estoque e agregações analíticas.

---

## 3. Índices, Constraints e Integridade Referencial

Todos os índices e constraints abaixo estão declarados diretamente em `backend/prisma/schema.prisma`:

| Objeto / Tabela | Definição no Schema | Justificativa Técnica |
|---|---|---|
| **Unicidade Multi-Tenant (`UNIQUE`)** | `Organizacao(slug)`, `Loja(organizacaoId, slug)`, `Usuario(organizacaoId, email)`, `Usuario(matricula)`, `RegistroDesligamento(organizacaoId, vendedorRefId)`, `Categoria(lojaId, nome)`, `Pedido(organizacaoId, codigo)` | Impõe regras de negócio diretamente no banco (evitando duplicidade sob concorrência) sem impedir que organizações ou filiais diferentes usem o mesmo e-mail, slug de filial ou nome de categoria. |
| **Precisão Monetária** | `@db.Decimal(10, 2)` em `Produto.preco`, `Pedido.valorTotal`, `ItemPedido.precoUnitario/subtotal`, `Movimento.precoUnitario/valorTotal` | Evita erros de arredondamento binário de `FLOAT`/`DOUBLE` em somatórios contábeis e relatórios executivos. |
| **Índices de `Usuario`** | `[organizacaoId, email]`, `[organizacaoId, role]`, `[organizacaoId, situacao]`, `[lojaId]`, `[matricula]` | Acelera login, validação de último `ADMIN ATIVO`, filtros de situação (`ATIVO`/`SUSPENSO`/`FERIAS`), listagem por filial e busca por matrícula. |
| **Índices de `Produto`** | `[organizacaoId, lojaId, ativo]`, `[lojaId, categoriaId, quantidade]`, `[lojaId, fornecedorId]`, `[lojaId, quantidade]`, `[lojaId, nome]` | Suporta listagem paginada por filial/status, alertas de estoque baixo (`quantidade < 10`), KPIs por categoria/fornecedor e ordenação/filtro por nome. |
| **Índices de `Pedido`** | `[organizacaoId, lojaId, createdAt]`, `[organizacaoId, vendedorRefId, createdAt]`, `[lojaId, status, tipo, createdAt]` | Acelera listagem cronológica paginada, sigilo de `OPERADOR` (`vendedorRefId`) e agregações de pedidos `CONCLUIDO` por tipo e data. |
| **Índices de `ItemPedido`** | `[pedidoId]`, `[produtoId]` | Acelera carregamento dos itens de um pedido e checagem de histórico antes de decidir entre Hard Delete e Soft Delete de um produto. |
| **Índices de `Movimento`** | `[organizacaoId, lojaId, data]`, `[organizacaoId, vendedorRefId, data]`, `[lojaId, produtoId, data]`, `[pedidoId]` | Sustenta o livro-razão paginado, histórico por produto, rankings e linha do tempo `1m`/`6m`/`1y` por vendedor e reconciliação de pedidos. |
| **Índices de `RegistroDesligamento`** | `[organizacaoId, dataDemissao]`, `[organizacaoId, matricula]` | Acelera filtro de ex-colaboradores e reemissão do relatório final de desligamento por matrícula. |

### Política Híbrida de Integridade Referencial
- **Catálogo e Lojas (`Produto`, `Categoria`, `Fornecedor`, `Loja`):** *Soft Delete* (`ativo = false`) automático caso o `ADMIN` tente `DELETE` em registros com histórico vinculado, evitando erro `500` de FK (`P2003`) e bloqueando novas vendas em itens inativos (`400`).
- **Colaboradores (`Usuario`):** *Hard Delete Auditável* com `ON DELETE SET NULL` em `Pedido` e `Movimento`, preservando histórico por meio dos snapshots congelados e da tabela `RegistroDesligamento`.

---

## 4. Transações, Concorrência e Prevenção de Condições de Corrida

O projeto usa `prisma.$transaction` em todas as mutações multi-tabela críticas e combina locks pessimistas com idempotência:

1. **Criação de Pedido Multi-Item (`createOrder` em `orderService.js`):**
   - Agrupa itens repetidos no carrinho e ordena `produtoId` em ordem crescente (`ORDER BY id ASC`) para **evitar deadlocks circulares** entre carrinhos concorrentes.
   - Adquire lock pessimista no PostgreSQL: `SELECT ... FROM "Produto" WHERE id = ANY(...) AND "organizacaoId" = ... AND "lojaId" = ... ORDER BY id ASC FOR UPDATE`.
   - Valida produto ativo e saldo disponível **depois** da trava, congela preços, cria `Pedido` + `ItemPedido`, atualiza `Produto` e registra `Movimento` atomicamente.
   - Proteção adicional contra duplicidade: `Idempotency-Key` (`${orgId}:${lojaId}:${key}`, TTL 10 min, `409` se `PROCESSING`, replay se `DONE`).
2. **Estorno / Cancelamento (`cancelOrder` em `orderService.js`):**
   - Trava primeiro o `Pedido` (`SELECT ... FROM "Pedido" ... FOR UPDATE`) impedindo dois estornos simultâneos do mesmo pedido.
   - Carrega os `ItemPedido` ordenados por `produtoId ASC` e trava os `Produto` na mesma ordem crescente (`ORDER BY id ASC FOR UPDATE`) antes de reverter saldos, validar se reposição estornada não gera saldo negativo, gravar movimentos com `estorno = true` e atualizar o pedido para `CANCELADO`/`ESTORNADO`.
3. **Ajuste Unitário de Estoque (`adjustProductStock` em `productService.js`):**
   - Combina `Idempotency-Key` (10 min) + debounce de clique duplo (`1200 ms`, HTTP `429`) + transação com **`SELECT ... FROM "Produto" p JOIN "Loja" l ... FOR UPDATE OF p`**. O `OF p` garante trava exclusiva apenas na linha do produto, sem bloquear a tabela `Loja` para outras vendas simultâneas na mesma filial.
4. **Onboarding de Organização (`registerOrganizationAndAdmin` em `authService.js`):**
   - Cria `Organizacao` + `Loja` Matriz + `Usuario` fundador `ADMIN` + matrícula `MAT-XXXXX` em uma única transação atômica.
5. **Importação de Planilha (`mode=commit` em `productSpreadsheetService.js`) e Demissão (`DELETE /users/:id` em `userService.js`):**
   - Ambas rodam em `prisma.$transaction` garantindo comportamento *all-or-nothing* (ou grava tudo íntegro, ou faz rollback completo).

---

## 5. Consultas Custosas, Paginação, N+1 e Otimizações

### O que já foi otimizado no código
- **Eliminação de N+1 em rankings e métricas analíticas:** `/movements/performance`, `/movements/performance/:refId`, `/movements/user-stats`, `/suppliers/stats` e `/products/stats` utilizam agregações em **SQL nativo parametrizado (`$queryRaw`)** direto no PostgreSQL — eliminando o gargalo de N+1 que atingia `3.117,9 ms` na baseline de 08/11/2026.
- **Consultas paralelas nas listagens paginadas:** `listProductsPaginated`, `listOrdersPaginated` e `listMovementsPaginated` disparam `findMany` e `count` em paralelo com `Promise.all`, aplicando teto padrão de `100` registros por página.
- **Pooling de conexões em nuvem:** instância singleton `PrismaClient` (`prismaClient.js`) conectada ao endpoint `-pooler` (PgBouncer) do Neon com `&connect_timeout=15`.
- **Redução de round-trips WAN:** `userCache` (TTL `60s`) e `namesCacheByScope` (TTL `30s`) com invalidação imediata nas escritas.

### Consultas que merecem atenção com crescimento do volume (transparência honesta)
- **Bypass de `limit="all"`:** `listOrdersPaginated`, `listMovementsPaginated` e `listProductsPaginated` ainda aceitam `limit === "all"`, removendo `take` (usado hoje pelo gráfico mensal do dashboard — pendência mapeada para criar `GET /movements/flow-summary` agregado no PostgreSQL).
- **Loops sequenciais dentro da transação de `createOrder`:** `orderService.js` (linhas 329–358) executa `for ... await` criando cada `ItemPedido`, atualizando cada `Produto` e criando cada `Movimento`. Para carrinhos de 1 a 10 itens o impacto é baixo, mas em carrinhos com dezenas de itens aumenta round-trips e tempo de retenção do lock `FOR UPDATE` — facilmente otimizável com `createMany` + `UPDATE ... FROM (VALUES ...)`.
- **Buscas textuais `contains` (`ILIKE '%termo%'`):** em tabelas de `Pedido` e `Movimento`, buscas textuais com coringa à esquerda não aproveitam índice B-Tree padrão (em milhões de registros exigiria índice `GIN` com extensão `pg_trgm`).
- **Paginação por `OFFSET` (`skip`/`take`):** degrada em páginas muito profundas com milhões de registros (solução futura: *keyset/cursor pagination*).
- **Ausência de `@db.VarChar(N)`:** colunas `String` hoje viram `TEXT` sem limite físico no banco (`ENTRADA-01`), confiando na camada de aplicação.

---

## 6. Respostas Prontas para Perguntas Clássicas de Banco de Dados

### 1. *"Por que escolheu PostgreSQL em vez de MongoDB ou outro NoSQL?"*
> "Porque o domínio do Estoque.OS é essencialmente relacional, multi-tenant e financeiro. Eu tenho relacionamentos fortes entre organizações, filiais, produtos, pedidos, itens e livro-razão, e preciso de garantias ACID rigorosas na baixa e no estorno de estoque. O PostgreSQL me entrega `NUMERIC/DECIMAL(10, 2)` sem erro de ponto flutuante, travas pessimistas por linha com `SELECT ... FOR UPDATE` (inclusive `FOR UPDATE OF p` em joins), constraints `UNIQUE` compostas por tenant e SQL analítico poderoso para rankings e faturamento via `$queryRaw`. Replicar esse nível de consistência transacional multi-tabela num NoSQL traria muito mais complexidade sem ganho real para esse domínio."

### 2. *"Por que estruturou as tabelas dessa maneira (`Pedido` + `ItemPedido` + `Movimento` + `RegistroDesligamento`)?"*
> "Eu separei o que é cadastro vivo do que é fato contábil histórico. As entidades cadastrais seguem 3FN, enquanto `ItemPedido` congela nome, preço unitário e subtotal no ato da venda, e `Pedido`/`Movimento` congelam snapshots do vendedor. `Pedido` modela o documento comercial (pagamento, comprovante, cliente, status de cancelamento), e `Movimento` atua como um livro-razão unificado de vendas, reposições, ajustes unitários e estornos (`estorno = true`). Já `RegistroDesligamento` combinado com `ON DELETE SET NULL` permite excluir fisicamente um colaborador demitido liberando seu e-mail sem perder nenhum dado de faturamento ou ranking histórico."

### 3. *"Como você evita inconsistências nos dados?"*
> "Em três camadas complementares: no **schema do banco**, com `Decimal(10, 2)`, chaves estrangeiras, `UNIQUE` compostas por organização/loja e Soft Delete automático para catálogo com histórico; na **camada transacional**, usando `prisma.$transaction` em todas as operações compostas (onboarding, pedido multi-item, estorno, importação em lote e demissão) garantindo comportamento *all-or-nothing*; e na **camada analítica**, onde todas as queries de faturamento e ranking filtram explicitamente `estorno = false` e pedidos `CONCLUIDO` para que cancelamentos nunca contaminem os números."

### 4. *"Como você impediria duas operações conflitantes simultaneamente (ex.: dois vendedores vendendo a última unidade no mesmo milissegundo)?"*
> "Na baixa e estorno de estoque eu nunca confio em leitura seguida de escrita comum. Dentro da transação do PostgreSQL, eu executo `SELECT ... FOR UPDATE` nas linhas dos produtos envolvidos — e em pedidos multi-item eu ainda ordeno os IDs de forma crescente (`ORDER BY id ASC`) antes do lock para impedir deadlocks circulares. A segunda transação concorrente aguarda no banco o commit da primeira e, ao receber a trava, já enxerga o saldo decrementado; se não houver mais estoque suficiente, recebe HTTP `400` limpo sem jamais gerar saldo negativo. Para evitar cliques duplos do mesmo cliente, somo a isso `Idempotency-Key` e debounce de `1,2s` no ajuste unitário."

### 5. *"Como você lidaria com milhões de registros nesse banco?"*
> "Hoje o sistema usa paginação `OFFSET` (`skip`/`take`) e ainda permite `limit=all` em alguns endpoints — o que atende bem redes de pequeno e médio porte, mas degradaria na casa dos milhões de registros. Para escalar para essa escala, eu seguiria um plano claro em cinco passos: (1) remover `limit=all` criando endpoints agregados como `GET /movements/flow-summary`; (2) migrar a paginação de `Pedido` e `Movimento` para **cursor-based pagination (keyset)** sobre `(createdAt, id)` / `(data, id)`; (3) aplicar **particionamento declarativo no PostgreSQL** por data (`PARTITION BY RANGE`) ou por `organizacaoId` nas tabelas históricas `Movimento` e `Pedido`, aliado a *materialized views* para dashboards anuais; (4) adicionar índices `GIN` com `pg_trgm` para buscas textuais `ILIKE`; e (5) usar **Read Replicas** para separar cargas pesadas de relatórios/dashboards das transações de PDV."

### 6. *"O que você faria para otimizar consultas lentas?"*
> "Sempre começo medindo antes de otimizar: olho os logs estruturados do Pino (`durationMs` + `requestId`) para identificar o endpoint ofensor e rodo `EXPLAIN (ANALYZE, BUFFERS)` no PostgreSQL para verificar se há *Seq Scan*, ordenação em disco ou excesso de round-trips. No Estoque.OS já apliquei isso na prática ao substituir consultas N+1 de ranking por `$queryRaw` agregado e ao criar índices compostos iniciando por `organizacaoId` e `lojaId`. Olhando o código atual, os próximos ganhos concretos de banco seriam substituir o `limit=all` do gráfico mensal por uma agregação `DATE_TRUNC` no SQL e trocar os loops `for ... await` de `createOrder` por `createMany` + update em lote para reduzir round-trips dentro da transação."
