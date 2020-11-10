### Especificação do processo de Atualização dos dados de um produto

* Aluno: Guilherme Santiago Reis - 31920918 - Atualizar dados de um produto

![BPMN - Atualizar dados de um produto](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas-de-uso/_empresa-att-produto/Empresa%20-%20Atualizar%20Produto%2002%20v2.png)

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

