# dotnet-react-finance-tracker

## Objetivo
Sistema de **controle financeiro pessoal e empresarial** que resolve o problema de organizar receitas e despesas, classificá-las por categoria e visualizar a saúde financeira por meio de dashboards (totais do mês, saldo acumulado, distribuição de despesas por categoria e evolução mensal). Permite que o usuário tenha visão clara de para onde o dinheiro vai e como o saldo evolui ao longo do tempo.

## Stack
- **Backend:** .NET 8, ASP.NET Core WebApi, MediatR (CQRS), AutoMapper, FluentValidation, JWT Bearer, Serilog
- **Frontend:** React 18, TypeScript, Vite, React Query (TanStack), React Router, React Hook Form + Zod, Recharts, Axios
- **Banco:** PostgreSQL 16 (provider Npgsql) com Entity Framework Core 8
- **Cloud:** Containerização com Docker / docker-compose (deploy compatível com Azure App Service, AWS ECS ou Render)
- **Testes:** xUnit, FluentAssertions, NSubstitute, Testcontainers (backend) · Vitest + React Testing Library (frontend)

## Arquitetura
- **DDD** — entidades, regras de domínio (`Transaction`, `Category`, `User`) e exceções de domínio isoladas em `FinanceTracker.Domain`, sem dependências de infraestrutura.
- **CQRS** — separação explícita de Commands e Queries via MediatR, com `ValidationBehavior` como pipeline único.
- **SOLID** — controllers finos, handlers com responsabilidade única, inversão de dependência via interfaces de repositório no Domain e implementações no Infrastructure.
- **Clean Architecture** — camadas `Domain → Application → Infrastructure → WebApi`, com regra de dependência sempre apontando para dentro.

## Funcionalidades
- **Cadastro** — criação de usuários, categorias e lançamentos (receitas/despesas).
- **Edição** — atualização de categorias e transações com validação de regras (valor > 0, tipo `Income`/`Expense`).
- **Exclusão** — remoção de transações e categorias (categoria com lançamentos vinculados retorna 422).
- **Listagem** — paginação, ordenação e isolamento por `userId` em toda query.
- **Filtros** — por tipo (receita/despesa), categoria, intervalo de datas, faixa de valor e descrição (partial, case-insensitive).
- **Autenticação** — registro e login com JWT Bearer; rotas protegidas no front por guard de rota; interceptor Axios injeta o token e trata 401.
- **Dashboards** — totais do mês, agregação por categoria (pizza), série mensal (barra/linha) e saldo acumulado (área).

## Como executar
```bash
docker-compose up -d
```

Esse comando sobe Postgres, API e frontend. A aplicação fica disponível em:

- **Frontend:** http://localhost:5173
- **API + Swagger:** http://localhost:5000/swagger

Para rodar fora do Docker:

```bash
# Banco
docker-compose up -d financetracker.database

# Migrations + API
dotnet ef database update --project api/src/FinanceTracker.Infrastructure --startup-project api/src/FinanceTracker.WebApi
dotnet run --project api/src/FinanceTracker.WebApi

# Frontend
cd front && npm install && npm run dev
```

## Prints
Adicionar imagens das telas:

- `docs/print-dashboard.png` — tela de dashboards com gráficos (pizza, barra, área).
- `docs/print-transacoes.png` — listagem de transações com filtros aplicados.
- `docs/print-cadastro.png` — formulário de novo lançamento (validação Zod inline).
- `docs/print-login.png` — tela de autenticação.

## Aprendizados demonstrados
O projeto prova, na prática, domínio de:

- **CQRS com MediatR** — Commands e Queries separados, pipeline de validação centralizado, handlers coesos.
- **DTOs por camada** — `Command`/`Query` (Application) ↔ `Entity` (Domain) ↔ `Response DTO` (WebApi); nunca expor entidades no contrato HTTP.
- **Handlers e Repository Pattern** — interfaces no Domain, implementações EF Core no Infrastructure; queries complexas encapsuladas em repositórios específicos sem vazar `IQueryable`.
- **React Query** — cache de servidor, invalidação granular após mutations, eliminação de Redux para estado de API.
- **TypeScript estrito** — tipos compartilhados, schemas Zod como fonte única de validação no client espelhando os Commands do back.
- **Recharts** — composição de `PieChart`, `BarChart`, `LineChart` e `AreaChart` para storytelling financeiro.
- **Validação de formulário em dois lados** — Zod (UX imediata) + FluentValidation (verdade final no servidor).
- **Clean Architecture estrita** — Domain sem referência a EF Core, ASP.NET ou Npgsql; trocar de provider exige alterar apenas Infrastructure.
- **Segurança** — autenticação JWT, isolamento por `userId` em toda query, middleware global mapeando exceções para `{ type, error, detail }` sem vazar stack trace.
- **Testes em camadas** — unit (handlers/validators com NSubstitute) + integração (repositórios contra Postgres efêmero via Testcontainers).
