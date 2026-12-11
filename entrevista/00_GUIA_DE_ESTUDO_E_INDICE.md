# Guia de Estudo e Índice — Defesa Técnica do Projeto Estoque.OS

Este diretório contém o seu kit completo de preparação para entrevistas técnicas (e conversas com RH/gestores) de Engenharia de Software sobre o projeto **Estoque.OS** (aplicação Full-Stack SaaS B2B Multi-Organização e Multi-Filial para gestão de estoque, pedidos multi-item, livro-razão financeiro e equipes).

Todo o conteúdo aqui foi extraído e verificado diretamente no código-fonte real do repositório (`backend/src`, `backend/prisma/schema.prisma`, `backend/tests/multitenant_audit.test.mjs`, `frontend/src` e `DOCUMENTO_CONSOLIDADO_SISTEMA.md`). Nenhuma funcionalidade, métrica ou tecnologia foi inventada — e há separação explícita entre:

- **Implementado no código atual** (com evidências de arquivos, tabelas, rotas e mecanismos reais);
- **Decisões arquiteturais e trade-offs** (o *porquê* de cada escolha);
- **Limitações conhecidas e evolução futura** (como demonstrar maturidade de engenharia sem se sabotar).

> **Padrão visual adotado:** todos os fluxos de arquitetura, requisições e relacionamentos de banco neste kit são representados em **texto estruturado com setas (`ação A -> ação B`)** — sem blocos Mermaid — para leitura rápida e fácil visualização em qualquer editor.

---

## Mapa de Leitura (Ordem de Prioridade para Entrevista)

| Ordem | Arquivo | Foco Principal | Quando Estudar |
|---:|---|---|---|
| **01** | [01_APRESENTACAO_E_DIFERENCIAIS.md](./01_APRESENTACAO_E_DIFERENCIAIS.md) | **Vender o projeto:** pitch de abertura (45s e 2–3 min), problema resolvido, proposta de valor e os 8 diferenciais técnicos de maior impacto | Sempre primeiro — define a primeira impressão |
| **02** | [02_ARQUITETURA_E_FLUXOS.md](./02_ARQUITETURA_E_FLUXOS.md) | **Explicar o funcionamento:** arquitetura em camadas (SPA + monólito modular REST), comunicação, segurança, erros, 5 fluxos ponta a ponta com setas (`->`) e resumo falado de 1–2 min | Para perguntas de System Design e "como funciona por dentro?" |
| **03** | [03_BANCO_DE_DADOS_E_MODELAGEM.md](./03_BANCO_DE_DADOS_E_MODELAGEM.md) | **Domínio de dados:** 10 models + 4 enums, `Decimal(10,2)`, snapshots imutáveis, `FOR UPDATE` ordenado (`ORDER BY id ASC` e `FOR UPDATE OF p`), índices compostos, N+1 resolvido com `$queryRaw` e 6 perguntas clássicas de BD | Para entrevistas focadas em Backend e Dados |
| **04** | [04_TECNOLOGIAS_E_DECISOES_ENGENHARIA.md](./04_TECNOLOGIAS_E_DECISOES_ENGENHARIA.md) | **Justificar escolhas:** Node.js ESM / Event Loop (`bcryptjs` vs `bcrypt`), Express 5 vs Fastify, Prisma + `$queryRaw`, cache em memória vs Redis, processamento síncrono vs Workers/RabbitMQ/Kafka, Monólito Modular vs Microsserviços e Infra | Para perguntas de "por que você escolheu X em vez de Y?" |
| **05** | [05_RESPOSTAS_PRONTAS_ENTREVISTA.md](./05_RESPOSTAS_PRONTAS_ENTREVISTA.md) | **Respostas faladas naturais:** roteiros prontos (não robotizados) organizados por tema técnico para soar como engenheiro experiente | Revisão rápida na véspera ou 30 min antes |
| **06** | [06_GARGALOS_LIMITACOES_E_MELHORIAS.md](./06_GARGALOS_LIMITACOES_E_MELHORIAS.md) | **Análise crítica madura:** débitos reais identificados no código (`delay(1000)` no `apiClient`, `limit="all"`, bundle ~1 MB, loops em `createOrder`, JWT em `localStorage`), riscos de escala, melhorias futuras e fórmula de defesa | Para demonstrar senioridade e autocrítica real |
| **07** | [07_PERGUNTAS_DIFICEIS_E_SIMULACAO.md](./07_PERGUNTAS_DIFICEIS_E_SIMULACAO.md) | **Prova de fogo:** 18 perguntas difíceis (o que avaliam, resposta recomendada, o que evitar, aprofundamento) + guia de simulação interativa em 5 rodadas | Para treinar pressão e perguntas de follow-up |
| **Geral** | [DEFESA_TECNICA_ESTOQUE_OS.md](./DEFESA_TECNICA_ESTOQUE_OS.md) | **Resumo consolidado em arquivo único:** visão geral prática reunindo apresentação, fluxos, BD, tecnologias, limitações e 10 perguntas-chave num só lugar | Consulta rápida em um único arquivo |

---

## Ficha Técnica Rápida do Projeto (Fatos Verificados no Código)

- **Domínio:** SaaS B2B Multi-Organização e Multi-Filial (`Organizacao -> múltiplas Lojas`) com 2 portais independentes (`/admin/login` e `/login`), RBAC em 3 papéis (`ADMIN`, `GERENTE`, `OPERADOR`), controle de estoque/catálogo por filial, carrinho multi-item com estorno supervisionado, importação/exportação `.xlsx`/`.csv`, livro-razão (`Movimento`), desempenho de vendedores, 4 relatórios PDF A4 e gestão completa de RH/demissão auditável.
- **Tamanho verificado:** `134` arquivos / `23.426` linhas de código (`38` arquivos no backend, `81` no frontend, `14` no Prisma, `1` suíte E2E de `607` linhas).
- **Backend (`backend/`):** Node.js (ES Modules) + **Express 5 (`5.2.1`)** + **Prisma ORM (`6.16.2`)** + PostgreSQL (Neon com pooler PgBouncer) + **ExcelJS (`4.4.0`)** + Cloudinary SDK (`2.10.0`) + Multer (`2.5.0`) + Pino (`8.14.0`) + `bcryptjs` (`3.0.2`) + `jsonwebtoken` (`9.0.2`, travado em `HS256`, TTL `8h`) + Helmet + CORS multi-origem + `express-rate-limit` em 3 níveis (`trust proxy = 1`).
- **Superfície HTTP:** `57` rotas REST (`4` públicas + `53` protegidas) + `/uploads` (`dotfiles: "ignore"`), distribuídas em 8 módulos (`/auth`, `/stores`, `/users`, `/products`, `/categories`, `/suppliers`, `/orders`, `/movements`) + healthchecks `/` e `/test-db`.
- **Banco de Dados (`backend/prisma/schema.prisma`):** `10` models (`Organizacao`, `Loja`, `Usuario`, `RegistroDesligamento`, `Categoria`, `Fornecedor`, `Produto`, `Pedido`, `ItemPedido`, `Movimento`), `4` enums (`Role`, `MovimentoTipo`, `PedidoStatus`, `SituacaoFuncionario`) e `9` migrações SQL versionadas.
- **Frontend (`frontend/`):** React `19.1.1` + Vite `7.3.8` + React Router DOM `7.18.5` + Zustand `5.0.8` + Tailwind CSS `3.4.17` + Framer Motion `12.23.22` + Recharts `3.3.0`, build com `2.420` módulos (`1.020,48 kB` JS / `284,61 kB` gzip).
- **Infraestrutura e Deploy:** Frontend na **Vercel**, Backend no **Render**, Banco no **NeonDB** (PostgreSQL com PgBouncer `-pooler`) e mídias isoladas por tenant no **Cloudinary**.
- **Qualidade comprovada:** suíte E2E real (`multitenant_audit.test.mjs`) com **7/7 cenários aprovados** contra API + PostgreSQL Neon reais, `ESLint` zerado (`0` erros / `0` avisos) e `0` vulnerabilidades no frontend.

---

## Como Estudar Segundo o Tempo Disponível

### Se você tem 15 minutos antes da entrevista
1. Leia o **Elevator Pitch (45s)** e a **Versão Completa (2–3 min)** em [01_APRESENTACAO_E_DIFERENCIAIS.md](./01_APRESENTACAO_E_DIFERENCIAIS.md).
2. Revise o **Resumo Falado de 1–2 Minutos** no final de [02_ARQUITETURA_E_FLUXOS.md](./02_ARQUITETURA_E_FLUXOS.md).
3. Passe o olho nas **Top 5 Perguntas Difíceis** (Perguntas 1, 2, 4, 8 e 14) em [07_PERGUNTAS_DIFICEIS_E_SIMULACAO.md](./07_PERGUNTAS_DIFICEIS_E_SIMULACAO.md).

### Se você tem 1 a 2 horas
1. Estude os arquivos `01` a `04` em sequência, reescrevendo de cabeça em texto com setas o fluxo de **Pedido Multi-Item (`POST /orders`) -> Estorno (`POST /orders/:id/cancel`) -> Demissão Auditável (`DELETE /users/:id`)**.
2. Leia `06` para dominar a narrativa madura de trade-offs e limitações reais (especialmente: *cache/idempotência em memória vs Redis*, *`delay(1000)` no `apiClient`*, *`limit="all"`*, *loops em `createOrder`* e *JWT em `localStorage`*).
3. Pratique em voz alta usando `05` e `07`.

### Simulação Interativa
Quando quiser treinar respondendo sob pressão, peça diretamente no chat: **"Vamos iniciar a simulação de entrevista técnica do Estoque.OS"**. O roteiro completo de avaliação e 5 rodadas está em [07_PERGUNTAS_DIFICEIS_E_SIMULACAO.md](./07_PERGUNTAS_DIFICEIS_E_SIMULACAO.md).
