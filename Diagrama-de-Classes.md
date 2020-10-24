# Diagrama
![Diagrama de Classes](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas-de-classe/diagrama-SEM-metodos.png)

# Dicionário
### Classe Pessoa
Classe responsável por ambos atores do sistema (cliente e empresa)
* Nome: Nome da pessoa ou da empresa responsável pelo perfil
* Telefone: Telefone para contato
* Pessoa: Tipo de pessoa (Física ou Jurídica)
* Endereço: Endereço de cobrança
* Email: Email para contato


### Classe Cliente
Classe responsável pelos métodos do cliente
* Cadastro: Classe pessoa com os dados de cadastro
* Licenças: Lista ligada de licenças adquiridas


### Classe Empresa
Classe responsável pelos métodos da empresa
* Cadastro: Classe pessoa com os dados de cadastro
* Licenças: Lista ligada de licença anunciadas


### Classe Licença
Classe responsável pelo atributos de uma licença
* Nome: Nome da licença
* Valor: Valor da assinatura (mensal)
* Duração: Duração restante dessa licença
* Ativo: Booleano de verdadeiro ou falso caso a assinatura esteja ou não ativa


### Classe Produtos
Classe responsável pela lista ligada de licenças
* lic: Classe Licença com os dados da licença
* prox_Lic: Ponteiro para a próxima licença da lista