# Sprint 6

## Participantes

### José Aquiles + Gabriel Tiveron

|Atividade|Descrição|
|--|--|
|Repositório| Api |
| Issue | [#3](https://github.com/Computer-Progress/api/issues/3) |
| Pull Request| [#13](https://github.com/Computer-Progress/api/pull/13) |
|O que foi feito| Foi testado as rotas de paper, supreção de logs da criação e inserção no banco de teste durante a execução e, por fim, retirado a tag WIP do PR |
|Problema| a rota de model não aparentava ser acessível para seu endpoint de POST o que impossibilita as outros endpoints desta rota, esta rota é dependencia para a rota de SOTA e paper-with-code-integration |
|Solução| avisar os mantenedores que a issue foi concluída com estes poréns e avisar que estamos aceitando qualquer sugestão para uma melhor implementação desta issue |

### Fellipe Araujo

|Atividade|Descrição|
|--|--|
|Repositório| Api |
| Issue | [#50](https://github.com/Computer-Progress/computerprogress.com/issues/50) e [#49](https://github.com/Computer-Progress/computerprogress.com/issues/49) |
| Pull Request| <ul><li>[#66](https://github.com/Computer-Progress/computerprogress.com/pull/66) - este Pull Request é referente a issue [#50](https://github.com/Computer-Progress/computerprogress.com/issues/50)</li><li>[#65](https://github.com/Computer-Progress/computerprogress.com/pull/65) - este Pull Request é referente a issue [#49](https://github.com/Computer-Progress/computerprogress.com/issues/49)</li></ul> |
|O que foi feito| <ul><li>Para o PR [#66](https://github.com/Computer-Progress/computerprogress.com/pull/66) foi corrigido o warning de propriedade inválida do componente TabIndicatorProps</li><li>Para o PR [#65](https://github.com/Computer-Progress/computerprogress.com/pull/65) foi corrigido o warning do atributo loading que sempre recebia o valor false </li></ul> |
|Problema| Em ambas as issues tive problemas para consertar os warnings. Apesar da solução de ambas ser relativamente "simples", gastei um certo tempo até conseguir resolver o problema e entender o que estava causando ele. |
|Solução| A solução para uma das issues foi desestruturar o objeto para pegar um determinado atributo (loading), e para a outra issue foi garantir a possibilidade de ter dois retornos no ternário |