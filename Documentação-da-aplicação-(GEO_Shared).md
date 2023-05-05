# Documentação:

**Link do protótipo: https://bit.ly/427cTfC**

## Descrição da aplicação

A aplicação consiste em ser um indexador de países, cidades e localidades trazendo consigo uma vaga quantidade de características, cujo o objetivo é trazer informações. 
Será utilizado a api do GEO_DB, em conjunto com SQLite e entre outros tipos de armazenamento.

**Telas:**

- Splash: A tela incial, para o carregamento da aplicação;
- Check: Tela para selecionar a forma de entrar na aplicação, sendo assim contendo duas, a de login e sign in;
- Login: Tela onde o usuário devera logar com a sua conta já criada, sendo o usuário e senha;
- sign in: Tela para cadastramento do usuário no banco de dados;
- HOME: Tela principal, onde contém os principais elementos da aplicação, sendo eles os dois menus, onde levam para outras áreas (também aparecendo nas respectivas) como a tela de busca e histórico. Além de ter uma visão geral dos países e cidades que a aplicação contém, também possuindo uma tela de boas vindas e destaque de países;
- Países: Tela onde apresenta o país que fora selecionado, contendo uma visão geral de suas principais características, como: bandeira, população, localização e sigla, tendo outros dados geográficos como longitude e latitude, número de regiões. Por fim abaixo contém as cidades mais populares do mesmo, seguido de um botão que leva para a tela de busca para o usuário poder ver outros países;
- Cidade: Assim como na tela de país, nessa é apresentado as principais características da cidade em questão, como o país dela, sua bandeira, capital, longitude, latitude, população, sigla, outras cidades populares de mesmo país e um botão para ver mais;
- Pesquisa: nessa tela o usuário poderá filtrar pelos principais países, assim como pesquisar um em específico;
- Histórico: Tela onde o usuário poderá ver os dados de sua navegação, sendo os últimos países em que entrou; 


## Diagrama de Classes

![](https://i.imgur.com/g7Yb6Aj.png)

## Diagrama de entidade e relacionamento

![](https://i.imgur.com/ccafhW0.png)




