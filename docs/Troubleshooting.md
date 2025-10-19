# Troubleshooting

Problemas comuns e soluções:

1) Erro de autenticação (login falha)
- Verifique `.env` (`VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`)
- Confirme se o email do usuário está confirmado no Supabase
- Confira redirect URLs nas configurações de Auth do Supabase

2) Dados não aparecem
- Policies/RLS podem bloquear acesso; garanta que filtros `user_id` estejam corretos
- Verifique se há registros no banco com o `user_id` do usuário atual
- Cheque erros no console e toasts; valide a consulta (`select`, `eq`, `order`)

3) CORS ou URL incorreta
- Use sempre a URL do projeto Supabase correta
- Evite trailing slashes incorretos

4) Porta ocupada
- Altere `server.port` no `vite.config.ts` (default 8080)

5) Build falha
- Verifique versões de Node/Bun
- Rode `npm install`/`bun install` novamente
- Limpe cache `node_modules`, reinstale e tente `npm run build`

6) Erro de tipos (TypeScript)
- Atualize tipos em `src/integrations/supabase/types.ts` se o schema mudar
- Ajuste interfaces e literais conforme novos campos

7) Toaster/Feedback não aparece
- Confirme providers/padrões em `src/App.tsx`
- Cheque import de `Toaster`/`Sonner` e `TooltipProvider`

8) Falha ao aplicar migrações
- Use ordem numérica em `supabase/migrations/*.sql`
- Se usar a CLI, garanta `project_id` correto em `supabase/config.toml`

Dicas gerais:
- Sempre checar o console do navegador e network
- Manter as variáveis `VITE_*` definidas no ambiente de deploy
- Conferir policies no Supabase quando houver restrição inesperada