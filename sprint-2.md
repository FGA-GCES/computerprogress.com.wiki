# Sprint 2
## Participantes
### José Aquiles
|Atividade|Descrição|
|--|--|
|Repositório| Computer progress |
| Issue | [#29](https://github.com/Computer-Progress/computerprogress.com/issues/29) |
| Pull Request| [#35](https://github.com/Computer-Progress/computerprogress.com/pull/35) |
|O que foi feito| foi feito o Dockerfile e o arquivo de docker-compose.|
|Problema| O frontend não possui Dockerfile nem arquivo de docker-compose, pra execultar o ambiente é necessário instalar as dependencias manualmente. |
|Solução| uso do docker para alinhar a versão do nodeJS com quem tiver trabalhando encima do frontend.|

### José Aquiles + Gabriel Tiveron
|Atividade|Descrição|
|--|--|
|Repositório| Api |
| Issue | [#9](https://github.com/Computer-Progress/api/issues/9) |
| Pull Request| [#10](https://github.com/Computer-Progress/api/pull/10) |
|O que foi feito| foi retirado um argumento que impedia instalação de dependencias exclusivas de desenvolvimento no no arquivo docker-compose de desenvolvimento.|
|Problema| o pytest estava listado como dependencia de desenvolvimento mas não estava sendo instalado ao buildar o ambiente|
|Solução| alterar o arquivo docker-compose.yml .|

|Atividade|Descrição|
|--|--|
|Repositório| Api |
| Issue | [#3](https://github.com/Computer-Progress/api/issues/3) |
| Pull Request| |
|O que foi feito| após descobrir mais ou menos como é feito para referenciar arquivos é foi descoberto que as rotas não são feitas de forma simples então necessário um pouco mais de estudo para resolver |
|Problema| descobrir se as rotas estão retornando 200 e impedir regressão durante o desenvolvimento|
|Solução| realizar testes unitários automatizados|