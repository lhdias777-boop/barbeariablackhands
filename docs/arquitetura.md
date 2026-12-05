# Arquitetura e publicação

| Camada | Referência no repositório Cloudflare |
| --- | --- |
| Interface | Páginas HTML, `styles.css` e JavaScript do site. `scripts/build-public.js` prepara os arquivos públicos. |
| Aplicação | `cloudflare/worker.js`, configuração em `wrangler.jsonc` e código do servidor em `server.js`. O pacote também oferece execução local via Node.js. |
| Dados | Supabase. O repositório contém SQL de pedidos, Pix e VIP e uma função em `supabase/functions/bh-password-derive/`. Esses arquivos não representam um inventário completo do banco em produção. |
| Pagamentos | Asaas para Pix, com separação entre sandbox e produção. O histórico contém geração e recuperação de QR, confirmação e diagnóstico de webhook. |
| WhatsApp | Links de atendimento no site e integração de notificações transacionais em `cloudflare/whatsapp.js`, com orientações em `WHATSAPP-SETUP.md`. |

## Repositórios

| Referência | Conteúdo identificado |
| --- | --- |
| [barbeariablackhands · cloudflare-blackhands](https://github.com/lhdias777-boop/barbeariablackhands/tree/cloudflare-blackhands) | Base de manutenção usada nesta documentação. Contém as páginas do site e os arquivos do Worker. Referência inspecionada em [1cc5b98](https://github.com/lhdias777-boop/barbeariablackhands/commit/1cc5b98f775b26ae678b8afc9147b0e3c1e18738). |
| [barbeariablackhands · main](https://github.com/lhdias777-boop/barbeariablackhands/tree/main) | Versão com adaptador Netlify. O repositório também preserva branches de preparação do Pix e de migração para Render. |
| [black-hands-barber · main](https://github.com/lhdias777-boop/black-hands-barber/tree/main) | Outra linha do projeto, com histórico de agendamento, área administrativa e integração Supabase. |
| [black-hands-barber · branches](https://github.com/lhdias777-boop/black-hands-barber/branches) | Trabalhos registrados em branches para financeiro Premium, lançamento ao marcar atendido e processamento de webhook Pix. A presença da branch informa onde o trabalho foi versionado. |

## Como conferir uma publicação

1. Identifique o ambiente, o domínio e o commit da mudança.
2. Confirme a origem da publicação no painel do Worker e registre a versão ativa. O domínio sozinho identifica o site acessado, mas pode servir conteúdo diferente do código visível no GitHub.
3. Na referência Cloudflare, o `package.json` exige Node.js 20 ou superior. Os comandos existentes são `npm start` para Node, `npm run dev:cloudflare` para desenvolvimento e `npm run check:cloudflare` para checagem de build e empacotamento. Use `npm run deploy:cloudflare` apenas no fluxo de publicação do projeto.
4. Após a publicação, use o [roteiro de validação](validacao.md) no ambiente correspondente. Se houver regressão, registre o impacto, a versão afetada e a última versão conhecida que passou no roteiro.

Guias já existentes no código incluem [Cloudflare](https://github.com/lhdias777-boop/barbeariablackhands/blob/cloudflare-blackhands/CLOUDFLARE_SETUP.md), [Pix/Asaas](https://github.com/lhdias777-boop/barbeariablackhands/blob/cloudflare-blackhands/PIX-ASAAS-SETUP.md) e [WhatsApp](https://github.com/lhdias777-boop/barbeariablackhands/blob/cloudflare-blackhands/WHATSAPP-SETUP.md). Mantenha valores de credenciais nos ambientes autorizados. Use dados fictícios ou evidências com dados pessoais ocultos nesta documentação pública.
