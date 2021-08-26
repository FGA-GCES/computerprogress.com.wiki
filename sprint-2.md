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

### Fellipe Araujo
|Atividade|Descrição|
|--|--|
|Repositório| [computerprogress.com](https://github.com/Computer-Progress/computerprogress.com) |
| Issue | [#27](https://github.com/Computer-Progress/computerprogress.com/issues/27) e [#28](https://github.com/Computer-Progress/computerprogress.com/issues/28) |
| Pull Request| <ul><li> [#33](https://github.com/Computer-Progress/computerprogress.com/pull/33) - este Pull Request é referente a issue [#27](https://github.com/Computer-Progress/computerprogress.com/issues/27) </li><li> [#39](https://github.com/Computer-Progress/computerprogress.com/pull/39) - este Pull Request é referente a issue [#28](https://github.com/Computer-Progress/computerprogress.com/issues/28) </li></ul> |
|O que foi feito| <ul><li> No PR [#39](https://github.com/Computer-Progress/computerprogress.com/pull/39) foi corrigido alguns bugs de estilização para dispositivos menores (Tablet e Mobile) na página inicial (Home). Esses bugs eram referentes a raio de bordas dos cards aplicados somente em alguns cantos; títulos nos cards sem quebra de linha (ou seja, quando muito grande, o título aparecia cortado); labels do eixo X do gráfico ficavam sobrepostos uns pelos outros em dispositivos menores; o gráfico em si não aproveitava bem o espaço interno do gráfico (ou seja, o gráfico estava encolhido e ainda havia espaços sobrando nas laterais que podiam ser aproveitados); centralização de alguns cards (em dispositivos mobile, alguns cards não apareciam centralizados). </li><li> No PR [#33](https://github.com/Computer-Progress/computerprogress.com/pull/33) foi realizado testes unitários de renderização para 9 componentes e 5 containers, totalizando uma cobertura de teste de aproximadamente 30% até o presente momento. </li></ul> |
|Problema| <ul><li> Para o PR [#39](https://github.com/Computer-Progress/computerprogress.com/pull/39), obtive problema para entender o funcionamento da biblioteca Material UI, muitos dos atributos dos componentes dessa biblioteca são md, ml, mt, etc, os quais não possuem nomes muito significativos. Também encontrei dificuldade para trabalhar com a estilização do gráfico e criar estilos condicionais para dispositivos maiores (Laptops) e menores (Tablet e Mobile). </li><li> Para o PR [#33](https://github.com/Computer-Progress/computerprogress.com/pull/33), obtive problemas com testes em arquivos que possuíam outros arquivos svg. Por padrão, o jest não consegue realizar a leitura de arquivos svg. </li></ul> |
|Solução| <ul><li> Para o PR [#39](https://github.com/Computer-Progress/computerprogress.com/pull/39) foi gasto certo tempo para estudo da documentação, a qual era grande e robusta, para entender o que significava cada um dos atributos dos componentes e realizar as devidas correções nos estilos. </li><li> Para o PR [#33](https://github.com/Computer-Progress/computerprogress.com/pull/33) foi necessário realizar uma configuração extra para que o jest passasse a interpretar arquivos svg. </li></ul> |