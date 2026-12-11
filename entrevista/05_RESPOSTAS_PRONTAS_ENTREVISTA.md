# 05 — Respostas Prontas para Entrevistas

> **Como usar este arquivo:** Não decore palavra por palavra. Leia o raciocínio de cada resposta para internalizar o vocabulário de Engenharia de Software e falar com naturalidade na conversa com o entrevistador. Todas as afirmações aqui correspondem 100% ao código real do **Estoque.OS**.

---

## 1. Abertura e Visão Geral do Projeto

### *"Qual foi o projeto técnico mais completo que você construiu recentemente?"*
> "Foi o **Estoque.OS**, um SaaS B2B full-stack de gestão de estoque, pedidos multi-item e equipes pensado para redes varejistas com uma ou várias filiais. Eu construí o backend em Node.js com Express 5, Prisma e PostgreSQL no Neon, e o frontend em React 19 com Vite e Zustand.
>
> O que tornou esse projeto realmente rico em engenharia foi sair do CRUD básico e enfrentar problemas reais de sistema comercial: isolamento multi-organização e multi-filial centralizado no servidor, controle de concorrência em pedidos multi-item para impedir furos de estoque e deadlocks, preservação contábil de vendas após reajustes de preço ou demissão física de vendedores, otimização de queries N+1 em nuvem e endurecimento de segurança de ponta a ponta."

---

## 2. Arquitetura, Multi-Tenancy e Fluxo de Requisições

### *"Como o frontend conversa com o backend e como você garante o isolamento entre empresas e lojas?"*
> "No frontend, todas as chamadas passam pelo `apiClient.js`, que lê o JWT e a filial selecionada pelo administrador no `useTenantStore` e injeta os cabeçalhos `Authorization: Bearer` e `X-Loja-Id`. Mas a regra principal da arquitetura é que o servidor **nunca** confia no frontend para decidir permissão ou escopo.
>
> Todo endpoint protegido passa primeiro pelo `authMiddleware` — que valida o JWT em `HS256` e carrega a sessão — depois pelo `roleMiddleware` para checar o papel (`ADMIN`, `GERENTE` ou `OPERADOR`), e por fim o controller chama um módulo central chamado `tenantScope.js`, dividido em `resolveReadScope` e `resolveWriteStore`. Para `GERENTE` e `OPERADOR`, qualquer `X-Loja-Id` enviado na requisição é ignorado e o servidor trava na filial vinculada à conta dele; para `OPERADOR`, ainda travamos pedidos, movimentações e relatórios no próprio `vendedorRefId`. Só o `ADMIN` pode alternar entre 'Todas as Lojas' ou uma filial específica, e mesmo assim toda troca é validada no banco contra a `organizacaoId` da sessão — se tentar acessar uma loja de outra empresa, devolvemos `404` para nem confirmar que aquele ID existe."

---

## 3. Concorrência, Deadlocks e Idempotência

### *"Como você evitou furos de estoque quando dois vendedores fecham vendas ao mesmo tempo?"*
> "Uma das preocupações centrais durante a implementação foi evitar *lost updates* e saldo negativo sob concorrência. Em vez de fazer um `findUnique` para checar o saldo e depois um `update`, toda criação de pedido multi-item, estorno e ajuste unitário roda dentro de uma transação ACID no PostgreSQL (`prisma.$transaction`) adquirindo lock pessimista com `SELECT ... FOR UPDATE`.
>
> No carrinho multi-item (`createOrder`), eu ainda agrupo produtos repetidos e ordeno os IDs de forma crescente (`ORDER BY id ASC`) antes de dar o `FOR UPDATE`. Essa decisão evita deadlocks circulares quando dois carrinhos simultâneos contêm os mesmos produtos em ordens diferentes. E no ajuste unitário, onde faço `JOIN` com a tabela `Loja`, uso `FOR UPDATE OF p` para travar apenas a linha do produto sem bloquear outras vendas simultâneas na mesma filial. Para fechar a proteção contra clique duplo ou retry de rede, adicionei `Idempotency-Key` isolada por organização e loja com TTL de 10 minutos, retornando `409` se a operação ainda estiver em andamento ou devolvendo o resultado salvo se já tiver concluído."

---

## 4. Banco de Dados, Integridade Financeira e Demissão Auditável

### *"Como você estruturou a parte financeira e o que acontece quando um produto muda de preço ou um vendedor é demitido?"*
> "Do ponto de vista de modelagem, o cuidado principal foi garantir que alterações futuras nunca reescrevam o passado contábil. Todos os valores monetários usam `Decimal(10, 2)` no PostgreSQL, e no fechamento de um pedido a tabela `ItemPedido` congela `produtoNomeSnapshot`, `precoUnitario` e `subtotal`. Além disso, um cancelamento nunca deleta o pedido: ele reverte o estoque em transação, marca o pedido como `CANCELADO`/`ESTORNADO` com motivo e responsável, e cria lançamentos inversos no livro-razão `Movimento` marcados com `estorno = true` — que são excluídos automaticamente de todos os cálculos financeiros e rankings.
>
> Já na gestão de colaboradores, eu escolhi uma abordagem híbrida bem consciente: no catálogo (`Produto`, `Categoria`, `Fornecedor`), uso *soft delete* automático para não quebrar referências históricas; mas na demissão de um usuário (`DELETE /users/:id`), eu excluo fisicamente o registro da tabela `Usuario` e removo o avatar do Cloudinary — liberando e-mail e credenciais — enquanto `ON DELETE SET NULL` mantém os pedidos e movimentos intactos com 6 colunas de snapshot do vendedor e uma tabela permanente `RegistroDesligamento`. Assim o histórico de vendas e o relatório mensal de desligamento em PDF continuam disponíveis para auditoria mesmo depois da conta apagada."

---

## 5. Performance, N+1 e Cache em Nuvem

### *"Qual foi a otimização de performance mais concreta que você fez nesse projeto?"*
> "Quando coloquei a API no Render conversando com o PostgreSQL no Neon, dois gargalos ficaram evidentes. O primeiro era N+1 nos rankings de vendedores e estatísticas por fornecedor — na baseline da auditoria, chegamos a picos de mais de 3 segundos sob concorrência. Eu reescrevi essas consultas pesadas para **SQL nativo agregado (`$queryRaw`)** direto no PostgreSQL e criei índices compostos começando por `organizacaoId` e `lojaId`.
>
> O segundo gargalo era a latência WAN de cerca de 140 milissegundos em toda requisição autenticada só para o `authMiddleware` checar no banco se o usuário, a organização e a loja continuavam ativos. Para resolver sem perder segurança, implementei um cache em memória (`userCache`, TTL de 60 segundos) com **invalidação ativa imediata** (`invalidateUserCache`) sempre que um colaborador é suspenso, entra em férias, muda de loja, é demitido ou quando a loja é inativada. Assim economizo ~140 ms no caminho feliz e continuo derrubando acessos bloqueados instantaneamente."

---

## 6. Segurança (AppSec) e Operação em Produção

### *"Quais cuidados de segurança e confiabilidade você aplicou no backend?"*
> "Eu tratei segurança em várias camadas. Na inicialização, o servidor aplica *fail-fast* em produção se `JWT_SECRET` estiver ausente ou menor que 16 caracteres. Na autenticação, senhas usam `bcryptjs` custo 10, o header exige formato estrito `Bearer`, e `jwt.verify` restringe explicitamente ao algoritmo `HS256`. Na borda HTTP, configurei `trust proxy` para que o rate limiting em 3 níveis (global, login e cadastro) leia o IP real atrás do Render, além de Helmet, CORS multi-origem normalizado e limite de 1 MB para payloads JSON.
>
> Nos arquivos e relatórios, blindei uploads com validação dupla de extensão e MIME, nomes aleatórios com `crypto.randomBytes`, timeout rígido de 10 segundos no Cloudinary com limpeza garantida do temporário no `finally` e prevenção de Path Traversal (`removeLocalUploadIfSafe`). Também apliquei `sanitizeSpreadsheetCell` contra Formula Injection nas exportações `.xlsx`/`.csv`, `escapeHtml` nos 4 geradores PDF A4 contra XSS e supressão de detalhes internos em erros 500 no `errorHandler`. Para operação, uso logs JSON estruturados com Pino carregando um `X-Request-Id` por requisição e **Graceful Shutdown** fechando HTTP e `prisma.$disconnect()` em `SIGTERM`/`SIGINT`."

---

## 7. Planilhas `.xlsx`/`.csv` Sem Serviços Extras

### *"Como funciona a importação em massa de produtos e por que fez no próprio Node.js?"*
> "Para empresas migrarem de planilhas sem depender de infraestrutura extra, implementei o motor de importação e exportação direto no backend com `ExcelJS`, limitado a `2 MB` e `5.000` linhas para proteger memória e Event Loop. Em vez de sair gravando linha a linha e deixar o banco pela metade se houver erro, dividi em duas fases: `mode=preview` lê o arquivo, normaliza cabeçalhos e formatos numéricos brasileiros (`R$ 1.250,50`) em memória, e devolve exatamente quais linhas têm erro e quais categorias/fornecedores novos serão criados; só depois `mode=commit` executa tudo atomicamente dentro de `prisma.$transaction`, abortando integralmente com `400` se qualquer linha for inválida."

---

## 8. Maturidade Técnica, Trade-offs e Evolução

### *"Olhando criticamente para o Estoque.OS hoje, o que você melhoraria numa próxima sprint?"*
> "Eu atacaria em ordem clara de impacto real. Primeiro, no frontend, corrigiria o `delay(1000)` fixo no `apiClient.js` — que hoje atrasa 1 segundo antes do `fetch` por conta do aviso de cold-start do Render — trocando por um timer que só exibe o toast se a resposta realmente passar de 1 segundo, além de aplicar `React.lazy` para quebrar o bundle único de ~1 MB e migrar as 2 últimas chamadas `fetch()` diretas de `EditarItem.jsx`.
>
> No backend e banco, criaria um endpoint SQL agregado `GET /movements/flow-summary` para remover `limit=all` das rotas paginadas e trocaria os loops `for ... await` dentro de `createOrder` por `createMany` + update em lote. Em segurança e DevOps, migraria o JWT de `localStorage` para cookies `HttpOnly` + Refresh Token sob domínio unificado, adicionaria `@db.VarChar` no Prisma e montaria um pipeline CI no GitHub Actions rodando ESLint e a suíte E2E. E, claro, antes de escalar o backend para 2+ instâncias, externalizaria `userCache`, idempotência e rate limit para **Redis**."
