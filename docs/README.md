# Documentação da Black Hands Barber Shop

Atualizada em 5 de dezembro de 2026. [Site em produção](https://barbeariablackhands.blackhands.workers.dev/).

- [Mapa do site e regras de operação](sistema.md)
- [Arquitetura, publicação e repositórios](arquitetura.md)
- [Histórico de atualizações e correções](historico.md)
- [Roteiro de validação e registro de evidências](validacao.md)

## Como manter a documentação atualizada

A pasta `docs/` concentra a documentação. Ao mudar uma tela, regra ou integração, atualize o guia correspondente e acrescente ao histórico a data, o motivo, o que mudou, o commit ou PR e a validação da versão testada. A referência para código é o commit publicado no ambiente em que cada teste foi feito.

Em cada atualização ou correção, execute o roteiro pertinente no **Remote Desktop Commander** e registre resultado, ambiente, versões e evidências. Se a ferramenta estiver desconectada ou faltar acesso à área em teste, mantenha a validação como pendente. Uma resposta HTTP ou revisão de código pode ser registrada como verificação parcial.

## Situação desta edição

A página inicial pública abriu por HTTP e o código das referências Git abaixo foi inspecionado. A revisão Git disponível na branch Cloudflare é anterior às alterações de dezembro já visíveis na página inicial de produção. A identificação do commit em produção e os testes de interface pelo Remote Desktop Commander estão pendentes.
