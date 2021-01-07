### Especificação do processo de Atualização dos dados de um produto

* Aluno: Guilherme Santiago Reis - 31920918 - Atualizar dados de um produto

![BPMN - Atualizar dados de um produto](https://github.com/Gui25Reis/Licenciei/blob/master/Arquivos/_cenario-de-negocios/_empresa-att-produto/Empresa%20-%20Atualizar%20Produto%20v2.png)

------

### Fluxo Principal

<table>
    <tr>
        <th colspan="2">Fluxo Principal</th>
    </tr>
    <tr>
        <th>Ações do Ator.</th>
        <th>Ações do Sistema.</th>
    </tr>
    <tr>
        <td>1. Empresa seleciona o produto.</td>
        <td>2. Sistema retorna as informações do produto.</td>
    </tr>
    <tr>
        <td rowspan="4">3. Empresa solicita a edição do produto.</td>
        <td>4. Sistema pede os dados que serão alternados.</td>
    </tr>
    <tr>
        <td>5. Sistema válida os dados.</td>
    </tr>
    <tr>
        <td>6. Sistema modifica dados do produto.</td>
    </tr>
    <tr>
        <td>7. Sistema manda um email para o usuário notificando sobre a alteração feita.</td>
    </tr>
</table>

------

### Fluxo Alternativo

<table>
    <tr>
        <th colspan="2">Fluxo Alternativo - Passo 5 - Novos dados inseridos são inválidos.</th>
    </tr>
    <tr>
        <th>Ações do Ator.</th>
        <th>Ações do Sistema.</th>
    </tr>
    <tr>
        <td rowspan="2"></td>
        <td>6. Sistema exibe mensagem informando que os dados inseridos são inválidos.</td>
    </tr>
    <tr>
        <td>7. Retorna para a página de inserir dados de pagamento.</td>
    </tr>
</table>

------

### Casos de Solicitação de Atualizar dados de um produto - Visão da empresa

<table>
    <tr>
        <td><b>Identificador</b></td>
        <td>UC002</td>
    </tr>
    <tr>
        <td><b>Nome</b></td>
        <td>Atualizar dados de um produto</td>
    </tr>
    <tr>
        <td><b>Atores</b></td>
        <td>Empresa</td>
    </tr>
    <tr>
        <td><b>Sumário</b></td>
        <td>Empresa seleciona um produto e atializa alguma informação</td>
    </tr>
    <tr>
        <td><b>Complexidade</b></td>
        <td>Média</td>
    </tr>
    <tr>
        <td><b>Pré-condições</b></td>
        <td>Produto já pré-cadastrado</td>
    </tr>
    <tr>
        <td><b>Pós-condição</b></td>
        <td>Dados do produto são atualizados com as novas informações e email sobre a alteração é enviado para o usuário</td>
    </tr>
    <tr>
        <td><b>Pontos de Inclusão</b></td>
        <td>Consultar seus produtos</td>
    </tr>
    <tr>
        <td><b>Pontos de Extensão</b></td>
        <td>Não há</td>
    </tr>
</table>


<br/><br/><br/>

# Enunciado - Atividade 04

1. Definir com o Grupo o caso de uso que ficará sob responsabilidade de cada membro do Grupo. Escolher casos de uso que tenha relação com a parte principal do negócio (ou seja que agregue um valor ao negócio). Ou seja, se o sistema for Sistema de Alguém compra alguma coisa de alguém os casos de uso a serem desenvolvidos, por exemplo, seriam: 
    - Aluno 1 - Realizar Pedido 
    - Aluno 2 - Entregar Pedido 
    - Aluno 3 - Acompanhar Pedido 

2. Cada aluno deve desenvolver a especificação do cenário para o seu caso de uso. 
3. Esquematize como seria a interação entre o ator(es) envolvido(s) e o caso de uso. Faça um rascunho no papel dessa interação, quais são as coisas que devem acontecer para que o Ator(es) atinjam a meta de negócio 
4. Descreva o fluxo principal dessa interação (caminho feliz - sequencia de passos do cenário que leva o Ator(es) atingir a meta) 
5. Descreva os fluxos alternativos dessa interação (cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção) 
6. Descreva Pré-condição - estado que o sistema deve estar para aquele caso de uso se realizar 
7. Descreva a Pós-condição - Estado que o sistema deve estar quando o caso de uso se encerra 
8. Preenche as informações gerais do caso de uso - Nome, Atores envolvidos, descrição 

Importante: os fluxos devem ser numerados, pois essa numeração é importante no tratamento dos fluxos alternativos 

Use os templates disponíveis para estudar e visualizar o formato das especificação de cenário de caso de uso - eles também serão explicados em sala de aula. 

Esse entrega tem dependência com a próxima entrega - diagrama de classes será gerado a partir da especificação do caso de uso. 

Essa entrega faz parte da Entrega 1.1 da N1.
