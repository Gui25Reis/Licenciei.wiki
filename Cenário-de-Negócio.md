## 1) Analise o cenário de negócio do tema de projeto escolhido pelo seu grupo

Usuários que buscam uma licença para o uso de programas, como por exemplo uma assinatura (mensal, anual, vitalícia..). E também empresas que buscam uma maneira mais fácil e ágil de poder vender suas assinaturas, tendo uma plataforma ampla para ser anunciada e também tornando a implementação de um programa pago mais fácil.



## 2) Definir as fronteiras do negócio a ser modelado. Definir quem e o que pode ter interação com o negócio

Usuário

Empresas que procuram vender seu produto através de uma assinatura



## 3) Liste as atividades de negócio. Faça uma lista das atividades de negócio que cada elemento participa

* Usuário
  * Se cadastrar no site
  * Realizar a compra de uma assinatura
  * Checar as informações (chave) e status (duração) de uma assinatura
  * Cancelar uma assinatura
  * Renovar uma assinatura com antecedência

* Empresas
  * Se cadastrar no site
  * Cadastrar um produto a ser vendido
  * Atualizar um produto já anunciado
  * Remover um produto já anunciado
  * Informações dos assinantes dos produto

* Sistema
  * Atualizar o banco de dados
  * Notifica (email) da compra efetuada
  * Notifica (email) o usuário que sua assinatura está para acabar (7 dias)
  * Notifica (email) a empresa que foi realizada uma venda
  * Informa (API) a empresa os assinantes atuais dela, com data de início e fim da assinatura



## 4) Identifique as informações de entrada e saída de cada atividade de negócio

### Cadastrar
![Cadastrar](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas/_cadastro-geral/Cadastro%20geral.png)

### Comprar
![Comprar](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas/_usuario-compra/Usuario%20-%20Compra.png)

### Atualizar licença
![Atualizar licença](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas/_usuario-att-licenca/Att%20Licen%C3%A7a.png)

### Atualizar dados de um produto
![Atualizar dados de um produto](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas/_empresa-att-produto/Empresa%20-%20Atualizar%20Produto%2002.png)

### Remover um produto
![Remover um produto](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas/_empresa-del-produto/Empresa%20-%20Deletar%20Produto.png)

### Registrar um produto
![Registrar um produto](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas/_empresa-res-produto/Empresa%20-%20Registrar%20Produto.png)
