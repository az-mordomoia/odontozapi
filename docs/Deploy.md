# Deploy

O Odonto PRO é uma SPA (Single Page Application) que pode ser hospedada em provedores de hospedagem estática (Vercel, Netlify, GitHub Pages) com backend gerenciado pelo Supabase.

Passos gerais:
1) Configurar variáveis de ambiente no provedor (use as mesmas chaves de `.env` com prefixo `VITE_`)
2) Fazer o build de produção
```bash
bun run build
# ou
npm run build
```
3) Publicar a pasta `dist/` (gerada pelo Vite)
4) Apontar `VITE_SUPABASE_URL` e `VITE_SUPABASE_PUBLISHABLE_KEY` para seu projeto Supabase em produção
5) Garantir que policies/RLS e migrações estão aplicadas no banco de produção

Vercel (exemplo):
- Importar repositório
- Definir `Build Command`: `npm run build`
- Definir `Output Directory`: `dist`
- Adicionar envs `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SUPABASE_PROJECT_ID`

Netlify (exemplo):
- Definir `Build command`: `npm run build`
- `Publish directory`: `dist`
- Variáveis `VITE_*` no painel de Environment

Supabase:
- Use um projeto distinto para produção
- Aplique migrações no banco de produção
- Configure autenticação (email templates, redirect URLs) e storage/policies

Verificação pós-deploy:
- Teste login/logout e persistência de sessão
- Verifique rotas protegidas e acesso a dados
- Cheque gráficos e listas em páginas críticas (Agenda, Pacientes, Financeiro)