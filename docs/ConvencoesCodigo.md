# Convenções de Código

Linguagem e padrões:
- TypeScript em todo o código (`.ts`/`.tsx`)
- Componentes React com PascalCase (ex.: `Patients.tsx`, `ProtectedRoute.tsx`)
- Hooks customizados com camelCase e prefixo `use` (ex.: `usePacientes.ts`)
- Imports absolutos via alias `@` para `./src` (configurado em `vite.config.ts`)

Estilo e linting:
- ESLint configurado em `eslint.config.js` com recomendações JS/TS e React Hooks
- Regra `react-refresh/only-export-components`: warn
- `@typescript-eslint/no-unused-vars`: desligado (evita fricção durante desenvolvimento)
- Utilize Prettier se preferir padronização adicional (não incluso atualmente)

UI/Estilo:
- Tailwind CSS e shadcn/ui para componentes e tokens de design
- Use utilitário `cn` (`src/lib/utils.ts`) para compor classes de forma segura (clsx + tailwind-merge)
- Temas via `next-themes`: preferir classes e tokens para cores/estados

Acesso a dados:
- Cliente Supabase tipado (`src/integrations/supabase/client.ts` + `types.ts`)
- Filtrar por `user_id` quando aplicável
- Tratar erros e feedback ao usuário via toasts (sonner / hooks `use-toast`)

Estrutura:
- Centralize lógica de negócio em hooks (`src/hooks`) e consuma-os nas páginas
- Componentes de UI reutilizáveis em `components/ui`

Boas práticas:
- Evitar duplicação de lógica de fetch em componentes; preferir hooks
- Manter tipagem forte com tipos literais (ex.: status `'Ativo' | 'Inativo'`)
- Isolar side-effects em `useEffect` e tratar estados de loading/erro
- Nunca commitar segredos; use `.env` e variáveis `VITE_*`