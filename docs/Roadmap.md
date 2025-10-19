# Roadmap (Sugerido)

Curto prazo:
- Padronizar hooks com React Query (cache, invalidação, loading/stale)
- Melhorar feedback e estados nas páginas críticas (Agenda, Financeiro)
- Adicionar paginação/virtualização em listas grandes
- Especificar e reforçar policies/RLS no Supabase
- Documentar tipos e contratos entre frontend e banco (types.ts)

Médio prazo:
- Suíte de testes (Jest + Testing Library) focada em hooks e componentes
- Upload e gestão de arquivos (radiografias/fotos) com Storage do Supabase e regras
- Relatórios avançados e exportação (CSV/PDF)
- Integração de notificações (email/SMS) para agendamentos
- Permissões por perfil (RBAC) mais granulares no frontend e backend

Longo prazo:
- Internacionalização (i18n)
- PWA (offline básico, instalação)
- Multi-clínica / multi-tenant com isolamento por `user_id` e/ou `clinic_id`
- Observabilidade (logs, métricas, monitoramento de erros)
- CI/CD com lint, build e testes automatizados

Observação:
- Este roadmap é uma sugestão inicial e deve ser validado com stakeholders e mantenedores.