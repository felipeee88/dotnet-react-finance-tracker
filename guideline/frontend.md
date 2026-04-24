# Guideline — Frontend (React + Vite)

Este documento define as convenções de arquitetura, código e UX para o frontend do **dotnet-react-finance-tracker**. Serve como referência ao implementar as telas de **Transações**, **Categorias** e **Dashboard**.

## Stack

- **React 18** + **TypeScript** (strict)
- **Vite** — build e dev server
- **React Query** (TanStack Query) — cache e estado de servidor
- **React Router** — roteamento com rotas protegidas
- **React Hook Form** + **Zod** — formulários tipados e validação
- **Recharts** — gráficos (pizza, barras, linhas, área)
- **Axios** — cliente HTTP com interceptors (JWT + tratamento de 401)
- **Vitest** + **React Testing Library** — testes
- **ESLint** + **Prettier** para padronização

## Estrutura de pastas

```
front/
└── src/
    ├── api/              (cliente axios, chamadas por recurso)
    ├── components/       (reutilizáveis — Button, Input, Modal, DataTable)
    ├── features/
    │   ├── auth/         (login, register, contexto de auth)
    │   ├── transactions/ (CRUD de receitas e despesas)
    │   ├── categories/   (CRUD de categorias)
    │   └── dashboard/    (gráficos Recharts, KPIs)
    ├── hooks/            (hooks customizados — useAuth, useDebounce)
    ├── lib/              (query client, utilitários, formatters)
    ├── routes/           (configuração React Router + rotas protegidas)
    └── types/            (tipos TypeScript compartilhados)
```

Regras:

- **api/** — um arquivo por recurso (`transactions.api.ts`, `categories.api.ts`, `dashboard.api.ts`), expondo funções que retornam dados já desembrulhados do envelope `{ data, success }`.
- **components/** — sem estado de servidor; só componentes de apresentação reutilizáveis.
- **features/** — cada feature é autocontida: componentes, schemas Zod, hooks específicos e services de API.
- **hooks/** — hooks realmente compartilhados entre features.
- **lib/** — sem componentes React; só utilitários puros (formatters de moeda/data, constantes).

## Comunicação HTTP

- **Axios client único** em `lib/axios.ts` com `baseURL = import.meta.env.VITE_API_URL`.
- **Request interceptor** injeta `Authorization: Bearer {token}` a partir do storage.
- **Response interceptor** trata 401 (limpa auth e redireciona para `/login`) e 403 (mensagem de acesso negado).
- Funções em `api/` retornam o **payload já desembrulhado** — o componente/hook nunca vê o envelope.

## React Query — convenções

- **Query keys** estáveis e hierárquicas:
  - `['transactions']` — lista base
  - `['transactions', { filters }]` — lista filtrada
  - `['transactions', id]` — detalhe
  - `['categories']` / `['dashboard', 'summary', month]`
- **Hooks por recurso** em `features/<feature>/hooks/` (ex.: `useTransactions`, `useCreateTransaction`).
- **Mutations invalidam** as queries relacionadas via `queryClient.invalidateQueries`. Não usar `setQueryData` otimista para operações críticas de lançamento financeiro — prefira refetch.
- `staleTime` razoável por recurso (ex.: categorias mudam pouco → 5min; transações → 30s).
- `retry: 1` global; mutations com `retry: 0` para não duplicar lançamento.

## Formulários (React Hook Form + Zod)

- Um **schema Zod** por formulário em `features/<feature>/schemas/`. O schema é a fonte única de verdade para tipos e validação.
- Tipos de formulário derivados: `type TransactionFormData = z.infer<typeof transactionSchema>`.
- `useForm<TransactionFormData>({ resolver: zodResolver(transactionSchema) })`.
- Submissão desabilita o botão enquanto a mutation está em voo.
- Erros 400 (`ValidationError`) do backend são mapeados de volta para os controles via `setError`.

## Roteamento e proteção

- React Router com lazy loading por feature: `const Transactions = lazy(() => import('features/transactions/routes'))`.
- Componente `<RequireAuth />` encapsula rotas autenticadas — lê o estado de auth e redireciona para `/login` se não autenticado.
- Token persistido em `localStorage` (chave única, ex.: `finance-tracker:auth`).

## Dashboards (Recharts)

- Cada gráfico em um componente dedicado dentro de `features/dashboard/components/`:
  - `ExpensesByCategoryChart` → `PieChart`
  - `MonthlyEvolutionChart` → `BarChart` ou `LineChart`
  - `BalanceAccumulatedChart` → `AreaChart`
- Componentes de gráfico são **burros**: recebem `data` já formatada via props. A busca/transformação vive no hook da feature.
- Cores derivadas de um tema central (`lib/theme.ts`) para consistência visual.
- `ResponsiveContainer` envolvendo todo gráfico; altura fixa em `rem`.

## Formatação e i18n

- Formatação de moeda via `Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' })` em utilitário central (`lib/format.ts`).
- Datas via `Intl.DateTimeFormat` ou `date-fns` (se adotado). **Converter UTC ↔ local** apenas na borda (entrada do usuário e exibição).
- Textos voltados ao usuário centralizados em constantes para permitir i18n futuro.

## Padrões de código

- **TypeScript strict** — nada de `any`; `unknown` quando necessário.
- **Componentes funcionais** apenas; sem class components.
- Nomes de arquivo em `kebab-case` (`transaction-form.tsx`, `transactions.api.ts`).
- Um componente exportado por arquivo; exports nomeados (`export function X`).
- Hooks customizados prefixados com `use`.
- Props tipadas via `interface` ou `type`; `children` com `React.ReactNode`.
- `OnPush`-style: memoizar listas pesadas com `useMemo`; callbacks passados para filhos com `useCallback` só quando o filho é `memo`.

## Estado

- **Estado de servidor** → React Query. Sem duplicar em contexto/zustand.
- **Estado de UI efêmero** (modal aberto, aba selecionada) → `useState` local.
- **Estado global de client** (usuário autenticado, tema) → Context leve ou Zustand se crescer. Para este projeto, Context basta.

## Testes

- **Vitest + RTL** com foco em:
  - Validação de formulários (schemas Zod aplicados corretamente, mensagens de erro)
  - Hooks de dados (mock do axios, asserção de chamadas e de chaves do Query)
  - Componentes de gráfico como smoke tests (renderiza sem quebrar com dados válidos)
- `@tanstack/react-query` em testes: criar um `QueryClient` novo por teste com `retry: false`.
- `msw` (opcional) para simular a API em testes mais complexos.

## Build e ambientes

- `npm run dev` — Vite em `http://localhost:5173`.
- `npm run build` — produção em `dist/`.
- Variáveis em `front/.env` (`VITE_API_URL`). Nunca colocar segredos — o frontend é público.
- `npm run lint` e `npm run test` passam como pré-requisito para merge.
