## O que a função das seeds?
As seeds foram criadas para popular o banco com valores pré estabelecidos, facilitando os testes, uma vez que sempre haverão dados para serem manipulados.
## Criação das seeds
Para acrescentar algum dado nos seeds deve-se preencher o arquivo **data** localizado em **projeto/application/libraries/seed**, para realizar a inserção deve-se observar os arrays contendo os valores que deveram ser inseridos,como visto na imagem abaixo.
![Exemplo de dados das seeds](https://github.com/projeto-hrm-crm/projeto/blob/master/uploads/seed.png)
## Arquivos utilizados
* Data -> Arquivo que contém os dados à serem inseridos no banco.
* Process -> Classe que contem as funções _truncate e _seed, responsáveis por limpar e preencher a tabela respectivamente.
* Seeds -> Classe onde onde é realizado o truncate do banco, e após isso as inserções.