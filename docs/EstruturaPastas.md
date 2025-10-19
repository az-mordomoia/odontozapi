# Estrutura de Pastas

Raiz do projeto:
- .env: variáveis de ambiente (não versionar chaves sensíveis)
- index.html: entrada do SPA
- package.json / bun.lockb / package-lock.json: gestão de dependências e scripts
- tailwind.config.ts / postcss.config.js: configuração de estilo
- tsconfig*.json: configuração TypeScript
- vite.config.ts: configuração de build e dev server
- supabase/: configurações e migrações SQL

src/ (código da aplicação):
- assets/: imagens e estáticos
- components/: componentes por domínio (agenda, pacientes, financeiro, etc.), layout e ui (base)
- contexts/: contextos React (ex.: AuthContext)
- hooks/: hooks customizados por domínio de negócio
- integrations/supabase/: cliente e tipos do Supabase
- lib/: utilitários e helpers
- pages/: páginas da aplicação, agrupadas por módulos
- index.css / App.css: estilos globais e específicos
- vite-env.d.ts: tipos Vite

Padrão por módulos:
- Cada módulo (ex.: financeiro, pacientes) possui hooks, componentes e páginas correspondentes, favorecendo separação de responsabilidades.

Boas práticas:
- Consumir hooks de dados nas páginas e componentes de alto nível
- Compartilhar UI básica via `components/ui`
- Manter lógica de autenticação no contexto e rotas protegidas