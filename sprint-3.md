# Sprint 3

## Participantes

### José Aquiles + Gabriel Tiveron

|Atividade|Descrição|
|--|--|
|Repositório| Api |
| Issue | [#3](https://github.com/Computer-Progress/api/issues/3) |
| Pull Request| [#13](https://github.com/Computer-Progress/api/pull/13) |
|O que foi feito| foi criado um banco de dados para testes, criação do setup contendo os headers de autenticação e a rota base utilizada em todos os testes, foram testadas as rotas de user e accuracy type |
|Problema| diferente do django o fastAPI não tem uma solução pronta para criar um banco de dados especificos para testes|
|Solução| Foi criado esse banco de dados de teste com auxílio da documentação do fastAPI e de algumas discussões na internet e ao aprender como funciona as fixtures do pytest|

### Damarcones

|Atividade|Descrição|
|--|--|
|Repositório| computerprogress.com |
| Issue | [#48](https://github.com/Computer-Progress/computerprogress.com/issues/48) |
| Pull Request| - |
|O que foi feito| Uma pesquisa para identificar as possiveis causas do erro e tentativa de implementação das soluções |
|Problema| Mudança de issue por falta de habilidades para cumprir a necessidade|
|Solução| Troca de issue para tentar recuperar o tempo perdido|

### Fellipe Araujo

| Atividade | Descrição |
| --------- | --------- |
| Repositório | [computerprogress.com](https://github.com/Computer-Progress/computerprogress.com) |
| Issue | [#51](https://github.com/Computer-Progress/computerprogress.com/issues/51) e [#43](https://github.com/Computer-Progress/computerprogress.com/issues/43) |
| Pull Request| <ul><li>[#53](https://github.com/Computer-Progress/computerprogress.com/pull/53) - este Pull Request é referente a issue [#51](https://github.com/Computer-Progress/computerprogress.com/issues/51)</li><li>[#56](https://github.com/Computer-Progress/computerprogress.com/pull/56) - este Pull Request é referente a issue [#43](https://github.com/Computer-Progress/computerprogress.com/issues/43)</li></ul> |
| O que foi feito | <ul><li>No PR [#53](https://github.com/Computer-Progress/computerprogress.com/pull/53) foi corrigido a posição do footer, pois ao diminuir o zoom da página, o footer nem sempre ficava no fim da página.</li><li>No PR [#56](https://github.com/Computer-Progress/computerprogress.com/pull/56) foi alterada a extensão de todos os arquivos necessários de *.js* para *.jsx*.</li></ul> |
| Problemas | Para o PR [#53](https://github.com/Computer-Progress/computerprogress.com/pull/53), encontrei um problema que, após as minhas correções para essa determinada issue, o bug do footer só foi corrido para o ambiente de desenvolvimento, para o ambiente de produção, o bug ainda permanecia. |
| Soluções | Para o PR [#53](https://github.com/Computer-Progress/computerprogress.com/pull/53), visto que o projeto utiliza o Next.js, o processo da geração de páginas estáticas ocorre de forma extremamente rápida, não dando tempo para o carregamento de determinadas estilizações. A solução foi adicionar um estilo global para o identificador *__next* para que, assim, sejam carregadas todas as estilizações antes da geração das páginas estáticas. |

### João
| Atividade | Descrição |
| -- | -- |
| Repositório | [api](https://github.com/Computer-Progress/api) |
| Issue | <ul><li>[#2](https://github.com/Computer-Progress/api/issues/2) - Setup CI/CD for backend</li><li>[#14](https://github.com/Computer-Progress/api/issues/14) - Code Style</li></ul> |
| Pull Request | <ul><li>[#8](https://github.com/Computer-Progress/api/pull/8) - Fix **#2** - Setup CI/CD</li><li>[#15](https://github.com/Computer-Progress/api/pull/15) - Fix **#14** - Code Style</li></ul> |
| O que foi feito | <ul><li>PR [#8](https://github.com/Computer-Progress/api/pull/8) - Issue [#2](https://github.com/Computer-Progress/api/issues/2): Os comandos de execução dos testes e da verificação de estilo do código foram adicionados no *README.md*.</li><li>PR [#15](https://github.com/Computer-Progress/api/pull/15) - Issue [#14](https://github.com/Computer-Progress/api/issues/14): Para que o código tenha uma boa manutenabilidade, foram corrigidos os erros de estilo do código.</li></ul> |
| Problema | <ul><li>PR [#8](https://github.com/Computer-Progress/api/pull/8) - Issue [#2](https://github.com/Computer-Progress/api/issues/2): Nenhum problema enfrentado.</li><li>PR [#12](https://github.com/Computer-Progress/api/pull/12) - Issue [#11](https://github.com/Computer-Progress/api/issues/11): Nenhum problema enfrentado.</li></ul> |
| Solução | <ul><li>PR [#8](https://github.com/Computer-Progress/api/pull/8) - Issue [#2](https://github.com/Computer-Progress/api/issues/2): Alterar o *README.md*.</li><li>PR [#15](https://github.com/Computer-Progress/api/pull/15) - Issue [#14](https://github.com/Computer-Progress/api/issues/14): Utilizar a ferramenta *Flake8* para encontrar os erros de estilo de código.</li></ul> |
