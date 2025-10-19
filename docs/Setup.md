# Setup & Instalação

Pré-requisitos:
- Node.js 18+ (ou Bun)
- Conta e projeto no Supabase

1) Clonar e instalar dependências
```bash
# Com Bun (recomendado)
bun install
# Ou com npm
npm install
```

2) Variáveis de ambiente
Crie/edite o arquivo `.env` na raiz do projeto com suas credenciais do Supabase:
```env
VITE_SUPABASE_PROJECT_ID="seu-project-id"
VITE_SUPABASE_PUBLISHABLE_KEY="sua-chave-publica"
VITE_SUPABASE_URL="https://seu-project-id.supabase.co"
```
Notas:
- Não compartilhe suas chaves públicas ou privadas.
- Os valores acima são exemplos; use os do seu projeto.

3) Configuração do Supabase (CLI opcional)
- O arquivo `supabase/config.toml` contém `project_id` (para uso com a CLI do Supabase).
- Migrações SQL estão em `supabase/migrations/*.sql`. Você pode:
  - Aplicar com a CLI (supabase db push) apontando para seu projeto, ou
  - Importar os arquivos `.sql` manualmente via o dashboard do Supabase.

4) Executar em desenvolvimento
```bash
# Com Bun
bun dev
# Ou com npm
npm run dev
```
A aplicação estará disponível em `http://localhost:8080`.

5) Build e Preview
```bash
# Build de produção
bun run build
npm run build

# Preview da build
bun run preview
npm run preview
```

Scripts úteis (package.json):
- dev: inicia servidor de desenvolvimento (Vite)
- build: gera build de produção
- build:dev: build com modo development
- lint: roda ESLint
- preview: inicia servidor de preview da build

Problemas comuns:
- Porta ocupada: ajuste `port` em `vite.config.ts`.
- Erros de autenticação: confirme `.env` e se o usuário está criado/confirmado no Supabase.
- CORS/URL incorreta: verifique `VITE_SUPABASE_URL` e policies no Supabase.