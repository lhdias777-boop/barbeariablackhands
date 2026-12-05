# Validação de atualizações e correções

Execute pelo **Remote Desktop Commander** em um computador autorizado. Registre o ambiente, o commit ou a versão publicada e a data em horário de Brasília. Para mudanças de interface, execute o cenário no desktop e na largura de celular. Para ações que gravam pedidos, reservas, assinaturas ou cobranças, use conta de teste e ambiente apropriado. Pix de teste deve usar o sandbox.

| Quando a mudança afeta | Validação mínima |
| --- | --- |
| Início, menu ou banner | Abra a página, teste destinos dos links e CTAs. No Black Natal, confirme que o agendamento recebe e exibe o combo selecionado. |
| Agendamento | Selecione cada barbeiro, abra Serviços e Data e hora, confira a disponibilidade e a ordem dos controles. Teste troca de barbeiro, horário ocupado e tentativa de reservar, em teste, um horário que fique indisponível durante o fluxo. |
| Conta e acompanhamento | Acesse com conta de teste, consulte a própria reserva e confira status, alteração ou cancelamento quando disponíveis. Após sair, verifique que os dados da sessão foram removidos da tela. |
| Loja | Pesquise, ordene, confira fotos, preços, carrinho, quantidades e total. Teste o link direto e a mensagem pronta de WhatsApp sem enviar. |
| VIP | Confira preço e benefício, elegibilidade de data, saldo e atualização após reservar. |
| Equipe e administração | Use os papéis de teste adequados. Confirme que cada barbeiro vê sua agenda e que o estado registrado aparece para a operação. |
| Financeiro | Confira um dia e uma semana com totais conhecidos. Concilie valores e quantidade de transações por período, pagamento e barbeiro. Valide o ticket médio com um período com movimento e outro sem transações quando ele estiver disponível. |
| Pix | No sandbox, verifique QR, código copia e cola, confirmação, expiração e retomada sem gerar cobrança duplicada. Se houver mudança no financeiro, confira o reflexo da confirmação na receita. |
| WhatsApp | Confira o opt-in, a mensagem preparada e o registro de entrega com um destinatário de teste autorizado. |
| Instalação do app | Confira o atalho de instalação no Android e o guia de adição à tela inicial no iPhone. Registre o dispositivo ou emulador usado. |

## Registro por mudança

```markdown
### AAAA-MM-DD · Título da atualização ou correção

- Motivo e impacto
- Mudança, telas afetadas e commit ou PR
- Versão publicada, ambiente e horário
- Validação pelo Remote Desktop Commander
- Cenário, passos, resultado esperado e resultado observado
- Resultado geral (Aprovado / Falhou / Pendente) e evidências
```

**Aprovado** indica que os cenários aplicáveis foram executados e os resultados bateram com o esperado na versão registrada. **Falhou** exige informar o cenário e o que foi observado. **Pendente** inclui falta de acesso, ambiente indisponível ou teste ainda incompleto.

## 05/12/2026 · Criação da documentação

- Página pública inicial consultada por HTTP, com resposta 200 e HTML contendo o banner Black Natal e links para Serviços, Agendar, Minha Conta, Planos VIP e Loja.
- A página de agendamento serviu HTML com Weligol e Kaique. Serviços, Conta, Acompanhar, Loja, VIP, Barbeiro, Admin e Financeiro também responderam com HTTP 200. O Financeiro apresentou a tela de acesso do painel Premium. O manifesto respondeu com o tipo de conteúdo esperado.
- Referências Git dos dois repositórios examinadas. O HTML público observado contém mudanças posteriores à revisão Cloudflare inspecionada.
- Validação pelo Remote Desktop Commander pendente. Nenhum computador apareceu conectado à sessão. Fluxos autenticados, disponibilidade, reservas, pagamentos e fechamento financeiro ainda precisam da conferência no aplicativo.
