# Histórico de atualizações e correções

Os registros de Git apontam para o trabalho versionado. Consulte a coluna de evidência para saber o que foi confirmado no código, observado publicamente ou solicitado.

| Quando | Área | Mudança e contexto | Evidência |
| --- | --- | --- | --- |
| 12/10/2026 | Agendamento | A tela inicial passa a abrir o agendamento ao clicar, com ajustes no fluxo de convidado e no Club. | [Git](https://github.com/lhdias777-boop/black-hands-barber/commit/c127bdd126a6593ad39d498b8777b71e01344dfd) |
| 13/10/2026 | Hospedagem | O repositório do site recebe um adaptador Netlify com controle de ativação de Pix em produção. | [Git](https://github.com/lhdias777-boop/barbeariablackhands/commit/07c31695cda8d18f50362f7b6c269486a436346d) |
| 14/10/2026 | Conta | Cadastro e login passam a associar ao cliente os agendamentos, perfil e dados de sessão. | [Git](https://github.com/lhdias777-boop/barbeariablackhands/commit/e98825c) |
| 14/10/2026 | VIP | O fluxo passa a considerar quatro benefícios semanais e disponibilidade específica para a semana escolhida. | [Git](https://github.com/lhdias777-boop/barbeariablackhands/commit/5936250) |
| 14/10/2026 | Operação | Painéis administrativos e do barbeiro passam a trabalhar com agenda e ações operacionais conectadas ao sistema. | [Admin](https://github.com/lhdias777-boop/barbeariablackhands/commit/c2d8e33) · [Barbeiro](https://github.com/lhdias777-boop/barbeariablackhands/commit/a689598) |
| 14/10/2026 | WhatsApp | Adiciona consentimento para notificações transacionais e suporte a uma fila com deduplicação. | [Git](https://github.com/lhdias777-boop/barbeariablackhands/commit/c43999c) |
| 15/10/2026 | Disponibilidade | Bloqueia horários ocupados na tela e reconfirma a disponibilidade antes do checkout. | [Git](https://github.com/lhdias777-boop/barbeariablackhands/commit/52eff90) |
| 15/10/2026 | Conta e Pix | Permite recuperar Pix pendente da própria reserva ou compra e verificar a expiração. | [Git](https://github.com/lhdias777-boop/barbeariablackhands/commit/8ff94df) |
| 15/10/2026 | Store | Acrescenta pesquisa, ordenação e fotos de produtos. | [Catálogo](https://github.com/lhdias777-boop/barbeariablackhands/commit/eb34f40) · [Fotos](https://github.com/lhdias777-boop/barbeariablackhands/commit/19a9b58) |
| 15/10/2026 | Financeiro | Separa o painel financeiro do ADM, organiza as receitas por data de pagamento e restringe movimentos ao intervalo escolhido. | [Painel](https://github.com/lhdias777-boop/barbeariablackhands/commit/1bd296b) · [Pagamento](https://github.com/lhdias777-boop/barbeariablackhands/commit/b2de29c) · [Período](https://github.com/lhdias777-boop/barbeariablackhands/commit/05c62f2) |
| 15/10/2026 | App e Pix | Adiciona instruções de instalação do app e diagnóstico do webhook Asaas no painel. | [App](https://github.com/lhdias777-boop/barbeariablackhands/commit/11b3487) · [Webhook](https://github.com/lhdias777-boop/barbeariablackhands/commit/1cc5b98f775b26ae678b8afc9147b0e3c1e18738) |
| 16/10/2026 | Financeiro | Há branches com painel Premium e registro único de pagamento no dia ao marcar atendimento. | [Premium](https://github.com/lhdias777-boop/black-hands-barber/tree/feat/financeiro-premium-20261016) · [Atendimento](https://github.com/lhdias777-boop/black-hands-barber/tree/feat/finance-attended-cash-receipt-20261016) |
| Nov–dez/2026 | Agendamento | Foi solicitado manter os cards Weligol e Kaique, com Selecionar serviço e Data e hora abaixo dos barbeiros, seguidos do botão laranja Agendar. Preservar agendamento e disponibilidade. | Nomes dos dois barbeiros observados no HTML de produção em 05/12. Disposição visual e fluxo completo pendentes. |
| Nov–dez/2026 | Promoções | Banner Black Natal com destino ao agendamento e pedido de pré-seleção do combo. | Banner e link ao agendamento observados no HTML inicial em 05/12. Pré-seleção e conclusão do fluxo pendentes. |
| Nov–dez/2026 | Loja | Foram solicitados ajustes de promoções, catálogo, ordenação, compartilhamento e mensagem de WhatsApp por produto. | Pedidos registrados. Conferência no app pendente. |
| Nov–dez/2026 | Horários e conta | Foram solicitados início às 9h, grade de agendamento de hora em hora, melhorias em Meus agendamentos e ações de alteração e cancelamento. Validar funcionamento e horários cadastrados por dia e barbeiro. | Pedidos registrados. Conferência no app pendente. |
| Dez/2026 | Relatórios | Inclusão de ticket médio nos relatórios financeiros diário e semanal. | Pedido registrado. Implementação e cálculo ainda a confirmar. |

Históricos completos de versionamento no [repositório Cloudflare](https://github.com/lhdias777-boop/barbeariablackhands/commits/cloudflare-blackhands/) e no [repositório Black Hands Barber](https://github.com/lhdias777-boop/black-hands-barber/commits/main/). Consulte as branches correspondentes para trabalhos fora das referências principais.
