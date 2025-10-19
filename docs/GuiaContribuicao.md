# Guia de Contribuição

Obrigado por contribuir com o Odonto PRO! Este guia ajuda a manter a qualidade e a consistência do projeto.

1) Preparando o ambiente
- Siga o guia de Setup (./Setup.md)
- Garanta variáveis `.env` configuradas
- Rode `bun dev` ou `npm run dev` para verificar se tudo está ok

2) Fluxo de trabalho recomendado
- Crie uma branch descritiva a partir da main (ex.: `feat/agenda-melhoria`, `fix/pacientes-bug`, `docs/atualizar-readme`)
- Faça commits pequenos e descritivos (ex.: `feat(agenda): adiciona confirmação de agendamento`)
- Abra Pull Request (PR) com descrição clara, screenshots (se UI) e checklist

3) Qualidade de código
- Rode `bun run lint` / `npm run lint` antes de enviar PR
- Mantenha tipos e interfaces atualizados ao alterar modelos de dados
- Evite duplicar lógica nos componentes; prefira hooks

4) Testes (sugestão)
- Não há suíte de testes incluída ainda; recomenda-se adicionar Jest/Testing Library
- Priorize testes em hooks e componentes críticos

5) Documentação
- Atualize a documentação se sua alteração impactar fluxos, APIs ou modelos (ex.: ./Arquitetura.md, ./PaginasHooks.md)

6) Segurança e dados
- Nunca commitar credenciais reais
- Respeitar RLS/policies no Supabase; não exponha dados de outros usuários

7) Revisão e aprovação
- PRs são revisados por mantenedores
- Feedbacks podem solicitar ajustes de estilo, acessibilidade e performance

8) Releases e versionamento (sugestão)
- Adotar SemVer ao publicar versões
- Manter CHANGELOG em futuras iterações