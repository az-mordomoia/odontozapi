# Páginas & Hooks

Páginas (rotas principais em `src/App.tsx`):
- /auth → Auth: login/registro de usuário
- /dashboard → Dashboard: visão geral, estatísticas (ex.: `useDashboardStats`)
- /patients → Patients: gestão de pacientes (hooks: `usePacientes`, `useFichaClinica`, `useOdontograma`, `useRadiografias`, `useReceituario`, `useFotos`)
- /appointments → Appointments: agenda e consultas (hook: `useAgendamentos`, `useHorariosDisponiveis`)
- /profile → Profile: dados do perfil do usuário (hook: `useProfile`)

Cadastros:
- /cadastros/dentistas → Dentistas (hook: `useDentistas`)
- /cadastros/os → Ordem de Serviço (hook: `useOrdemServico`)
- /cadastros/funcionarios → Funcionários (hook: `useFuncionarios`)
- /cadastros/fornecedores → Fornecedores (hook: `useFornecedores`)
- /cadastros/patrimonio → Patrimônio (hook: `usePatrimonio`)
- /cadastros/estoque → Controle de Estoque (hook: `useEstoque`)
- /cadastros/laboratorio → Laboratório (hook: `useLaboratorio`)
- /cadastros/convenios → Convênios (hook: `useConvenios`)
- /cadastros/honorarios → Tabela de Honorários (hook: `useHonorarios`)

Financeiro:
- /financeiro/contas-pagar → Contas a Pagar (hook: `useContasPagar`)
- /financeiro/contas-receber → Contas a Receber (hook: `useContasReceber`)
- /financeiro/fluxo-caixa → Fluxo de Caixa (hook: `useFluxoCaixa`)
- /financeiro/comissoes → Comissões (hook: `useComissoes`)
- /financeiro/cheques → Controle de Cheques (hook: `useCheques`)

Relatórios:
- /relatorios/ganho-dentista → Ganho por Dentista (hook: `useGanhoDentista`)
- /relatorios/financeiro → Relatório Financeiro (hook: `useRelatorioFinanceiro`)
- /relatorios/comissao → Relatório de Comissão (hook: `useRelatorioComissao`)

Pagamentos:
- /pagamentos/efetuar-pagamento → Efetuar Pagamento (hook: `usePagamentos`)

Utilitários:
- /utilitarios/manuais-codigos → Manuais e Códigos (hook: `useManuaisCodigos`)
- /utilitarios/contatos-uteis → Contatos Úteis (hook: `useContatosUteis`)

Configurações:
- /configuracoes/senha-admin → Senha Admin (hook: `useConfiguracoesRegistro` e outros)
- /configuracoes/informacoes-clinica → Informações da Clínica (hook: `useInformacoesClinica`)
- /configuracoes/permissoes → Permissões (hook: `useGlobalSearch`/`useProfile` auxiliares)

Padrões de hooks (exemplos):
- `usePacientes`
  - `fetchPacientes` com filtro `user_id` e status
  - `createPaciente`, `updatePaciente`, `deletePaciente` com feedback (sonner)
  - Estado local `pacientes` e `loading`

- `useAgendamentos`
  - `fetchAgendamentos(startDate?, endDate?)` com joins manuais (pacientes/dentistas/convenios)
  - `createAgendamento`, `updateAgendamento`, `deleteAgendamento`, `confirmarAgendamento`
  - Estado local `agendamentos` e `loading`

Boas práticas ao usar hooks:
- Tratar erros e mostrar toasts amigáveis
- Evitar lógica pesada em componentes; delegar aos hooks
- Passar `user.id` e `user` obtidos via `useAuth()` para filtrar dados
- Para listas grandes, considerar paginação/virtualização