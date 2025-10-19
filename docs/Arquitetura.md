# Arquitetura

Visão em camadas:
- UI/Apresentação: React + Tailwind + shadcn/ui
- Roteamento: React Router (SPA)
- Estado cliente/Server-state: Tanstack React Query (QueryClientProvider)
- Autenticação: Supabase Auth (AuthProvider + ProtectedRoute)
- Acesso a dados: Supabase JS Client tipado (types.ts)
- Infra: Vite (build), Next Themes (tema), ESLint, PostCSS/Tailwind

Principais blocos:
- src/main.tsx: bootstrap da aplicação (ThemeProvider + App)
- src/App.tsx: Providers, roteamento e rotas protegidas
- src/contexts/AuthContext.tsx: gerenciamento de sessão/usuário
- src/components/auth/ProtectedRoute.tsx: gate de acesso às páginas privadas
- src/integrations/supabase/client.ts: criação do cliente do Supabase com types
- src/integrations/supabase/types.ts: tipos gerados do schema (Tables, Insert, Update)
- src/hooks/*: lógica de negócio encapsulada por domínio (ex.: pacientes, agendamentos, financeiro)
- src/pages/*: páginas por módulo (Agenda, Pacientes, Financeiro, Relatórios, etc.)

Fluxo de Autenticação (alto nível):
1. AuthProvider inicializa e escuta onAuthStateChange (persistência/localStorage, autoRefresh)
2. Session e User são propagados via contexto
3. ProtectedRoute usa `useAuth()` para bloquear/permitir acesso
4. Hooks e páginas consultam `useAuth()` (ex.: user.id) e o Supabase client para filtrar/consultar dados

Fluxo de Dados (exemplo):
- Hook chama `supabase.from('<tabela>').select(...)` (com filtros por `user_id` e status)
- Normaliza/transforma dados (tipos literais e relacionamentos)
- Armazena estado local e dispara toasts/feedback
- Páginas consomem o hook e renderizam UI com componentes shadcn/ui

Estilo e Tema:
- Tailwind configurado em `tailwind.config.ts` com tokens CSS (via CSS variables)
- DarkMode via `next-themes` (ThemeProvider, atributo `class`)

Aliases e Build:
- Alias `@` aponta para `./src` (vite.config.ts)
- Dev server porta 8080

Segurança:
- Supabase Auth com persistência de sessão
- Policies/RLS no banco (definidas no Supabase) devem restringir acesso por `user_id`