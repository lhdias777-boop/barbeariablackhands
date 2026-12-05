# Mapa do site e regras de operação

A tabela mapeia o código da [branch Cloudflare](https://github.com/lhdias777-boop/barbeariablackhands/tree/cloudflare-blackhands). O [histórico](historico.md) indica quais alterações recentes ainda precisam de confirmação na versão publicada.

| Área | Tela e código de referência | Para que serve |
| --- | --- | --- |
| Início | `index.html`, `app.js`, `site-menu.js` | Apresentação, banners, atalhos de agendamento, serviços, planos, loja, avaliações e contato. |
| Serviços | `servicos.html`, `bh-services-live.js` | Consulta de serviços e combos gerenciados pela operação. |
| Agendamento | `agendar.html`, `booking.js` | Seleção de barbeiro, serviços, data e horário. Consulta disponibilidade e oferece pagamento no dia ou Pix conforme as regras vigentes. |
| Acompanhar | `acompanhar.html`, `acompanhar.js` | Consulta do estado de uma reserva pelo cliente. |
| Minha Conta | `conta.html`, `conta.js`, `account-dashboard-app.js`, `account-pix.js` | Perfil, agendamentos, pedidos, mensalidade e retomada do Pix pendente nos fluxos previstos pelo código. |
| Black Hands Store | `loja.html`, `store.js` | Catálogo, pesquisa, ordenação, carrinho, quantidades, total e pedido. |
| Planos VIP | `planos-vip.html`, `vip.js` | Oferta, adesão, benefícios semanais e uso dos benefícios da mensalidade. |
| Barbeiro | `barbeiro.html`, `barbeiro.js` | Agenda do profissional autorizado, atendimento e registro de situação da reserva. |
| Administração | `admin.html`, `admin-live.js`, `admin-extras.js` | Gestão operacional de reservas, equipe, conteúdo, catálogo e integrações, conforme a sessão administrativa. |
| Financeiro | `financeiro.html`, `financeiro.js` | Receitas, despesas, movimentos por período e exportação CSV no código de referência. Há também uma proposta de painel Premium em outro repositório. |
| Instalação no celular | `manifest.webmanifest`, `site-menu.js` | Atalho de instalação para Android e orientação de adição à tela inicial no iPhone. |
| Assistente e WhatsApp | `assistant.js`, `respostas-assistente.json`, `cloudflare/whatsapp.js` | Respostas no site, canais de contato e suporte a notificações transacionais com consentimento. A ativação e a entrega dependem da configuração do ambiente. |

## Regras que precisam ser conferidas quando mudarem

- **Disponibilidade.** Escolher o barbeiro e o dia, conferir duração dos serviços, horário limite e horários ocupados. Conferir novamente o horário antes de confirmar a reserva.
- **Pagamento.** Distinguir pagamento no dia de Pix pendente, confirmado, cancelado ou expirado. Ao retomar um Pix, recuperar a cobrança existente. Associar a confirmação à reserva, ao pedido ou à mensalidade correspondente.
- **Atendimento.** Conferir se a situação aparece na área da equipe. Validar que um atendimento pago no dia entra uma única vez no financeiro quando aplicável.
- **VIP.** Conferir a mensalidade ativa, o benefício elegível e o saldo após um agendamento. Verificar os dias aceitos e a relação entre o benefício e o serviço.
- **Loja.** Conferir preço promocional e total ao alterar quantidades, remover itens ou fechar o carrinho. Rever os links de produto e de WhatsApp quando houver mudanças nessas ações.
- **Relatórios.** Conciliar dia, semana, forma de pagamento e identificação do barbeiro nos lançamentos. Para o ticket médio solicitado, a definição proposta é receita elegível do período dividida pelo total de transações elegíveis do mesmo período. Confirmar com a operação se loja, VIP e outros lançamentos entram na mesma métrica e como exibir períodos sem transações. A implementação ainda precisa ser confirmada.
