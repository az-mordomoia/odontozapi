# Integração Supabase

Configuração:
- Cliente criado em `src/integrations/supabase/client.ts` com `createClient<Database>(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY)`
- Tipos gerados em `src/integrations/supabase/types.ts` (Tables, Insert, Update, Enums)
- Variáveis no `.env`:
  - `VITE_SUPABASE_PROJECT_ID`
  - `VITE_SUPABASE_PUBLISHABLE_KEY`
  - `VITE_SUPABASE_URL`

Autenticação:
- Contexto `AuthContext` gerencia `user`, `session` e `loading`
- Persistência de sessão no `localStorage`, autoRefresh habilitado
- `ProtectedRoute` bloqueia rotas quando não há usuário

Exemplos de uso (padrões):
```ts
// Buscar registros do usuário atual
const { data, error } = await supabase
  .from('pacientes')
  .select('*')
  .eq('user_id', user.id)
  .order('nome');

// Inserir registro
const { data, error } = await supabase
  .from('agendamentos')
  .insert([{ ...agendamento, user_id: user.id }])
  .select()
  .single();

// Atualizar registro
const { data, error } = await supabase
  .from('contas_pagar')
  .update({ status: 'Paga' })
  .eq('id', id)
  .select()
  .single();

// Autenticação
const { error } = await supabase.auth.signInWithPassword({ email, password });
const { error } = await supabase.auth.signUp({ email, password, options: { emailRedirectTo: window.location.origin + '/' } });
await supabase.auth.signOut();
```

Segurança (RLS):
- Configure policies no Supabase para garantir que usuários só acessem seus próprios dados (`user_id`)
- Valide campos críticos e normalize tipos (ex.: status literais)

Migrações:
- Arquivos SQL em `supabase/migrations/*.sql`
- Para aplicar em um projeto Supabase existente:
  - Via CLI: `supabase db push` (ajuste contexto para seu projeto)
  - Via Dashboard: cole os scripts `.sql` nas seções de SQL

Boas práticas:
- Evite consultas sem filtro por `user_id`
- Trate erros (`error`) e dê feedback ao usuário (toasts)
- Use tipos de `types.ts` para segurança de tipo nas tabelas