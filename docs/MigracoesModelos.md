# Migrações & Modelos de Dados

Fonte de verdade dos tipos: `src/integrations/supabase/types.ts` (gerado a partir do schema do Supabase).
Migrações SQL: `supabase/migrations/*.sql`.

Principais tabelas (resumo):

- pacientes
  - Campos-chave: `id`, `user_id`, `nome`, `email`, `telefone`, `status ('Ativo'|'Inativo')`, `created_at`, `updated_at`
  - Relacionada a: `agendamentos`, `radiografias`, `receituario` (via `paciente_id`)

- dentistas
  - Campos: `id`, `user_id`, `nome`, `cro`, `especialidade`, `telefone`, `email`, `status`
  - Usada por: `agendamentos` (via `dentista_id`)

- agendamentos
  - Campos: `id`, `user_id`, `paciente_id`, `dentista_id`, `data_agendamento`, `duracao`, `procedimento`, `status`, `tipo_atendimento`, `convenio_id?`, `valor?`, `confirmado`
  - Relacionamentos: `pacientes`, `dentistas`, `convenios`

- convenios
  - Campos: `id`, `user_id`, `nome`, `tipo`, `carencia_dias?`, `percentual_cobertura?`, `valor_consulta?`, `codigo?`, `status`

- estoque
  - Campos: `id`, `user_id`, `item`, `codigo`, `categoria`, `estoque`, `minimo`, `maximo`, `valor_unitario`, `observacoes?`

- ficha_clinica
  - Campos: `id`, `user_id`, `paciente_id`, diversos campos clínicos (histórico, exames, plano de tratamento, sinais vitais)

- contas_pagar
  - Campos: `id`, `user_id`, `fornecedor_id?`, `descricao`, `categoria`, `valor`, `data_vencimento`, `data_pagamento?`, `status ('Pendente'|'Paga'|'Vencida'|'Cancelada')`, `forma_pagamento?`, `observacoes?`
  - Relacionamento: `fornecedores` via `fornecedor_id`

- contas_receber
  - Campos: `id`, `user_id`, `paciente_id?`, `descricao`, `categoria`, `valor`, `data_vencimento`, `data_recebimento?`, `status`, `forma_pagamento?`, `observacoes?`

- comissoes
  - Campos: `id`, `user_id`, `dentista_id`, `data_inicio`, `data_fim`, `percentual_comissao`, `valor_comissao`, `valor_total_procedimentos`, `status`, `forma_pagamento?`, `data_pagamento?`, `observacoes?`

- contatos_uteis
  - Campos: `id`, `user_id`, `nome`, `telefone`, `categoria`, `email?`, `endereco?`, `horario_funcionamento?`, `tipo?`, `observacoes?`, `status`

- radiografias
  - Campos: `id`, `user_id`, `paciente_id`, `titulo`, `imagem_base64`, `data_exame?`, `laudo?`, `observacoes?`
  - Relacionamento: `pacientes`

- receituario
  - Campos: `id`, `user_id`, `paciente_id`, `data_prescricao`, `medicamentos (Json)`, `diagnostico?`, `validade?`, `observacoes?`
  - Relacionamento: `pacientes`

Observações:
- A coluna `user_id` é usada amplamente para segregar dados por usuário/tenant.
- Recomenda-se manter e revisar Row Level Security (RLS) e policies no Supabase para proteger as tabelas.
- Tipos literais (ex.: status) devem ser respeitados na aplicação para consistência.

Aplicando migrações:
- CLI: `supabase db push` (garanta `project_id` e contexto do seu projeto)
- Dashboard: rodar os `.sql` conforme a ordem numérica em `supabase/migrations/`