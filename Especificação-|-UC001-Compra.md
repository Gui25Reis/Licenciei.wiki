### Especificação do processo de Compra

* Eduardo Benitez de Siqueira - 31916661 - Compra
* Guilherme Santiago Reis - 31920918 - Atualizar dados de um produto

![BPMN - Compra](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas/_usuario-compra/Usuario%20-%20Compra%20v2.png)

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
        <td>1. Cliente busca por licença.</td>
        <td>2. Sistema retorna lista de produtos pertinentes a busca feita pelo usuário.</td>
    </tr>
    <tr>
        <td>3. Cliente solicita compra da licença.</td>
        <td>4. Sistema pede pelos dados de pagamento.</td>
    </tr>
    <tr>
        <td rowspan="2">5. Cliente insere dados de pagamento.</td>
        <td>6. Sistema valida os dados.</td>
    </tr>
    <tr>
        <td>7. Sistema envia email para o comprador e para o vendedor sobre a compra/venda.</td>
    </tr>
</table>

------

### Fluxo Alternativo

<table>
    <tr>
        <th colspan="2">Fluxo Alternativa - Passo 6 - Dados de pagamento inválidos</th>
    </tr>
    <tr>
        <th>Ações do Ator.</th>
        <th>Ações do Sistema.</th>
    </tr>
    <tr>
        <td rowspan="2"></td>
        <td>7. Sistema exibe mensagem informando que os dados inseridos são inválidos.</td>
    </tr>
    <tr>
        <td>8. Retorna para a página de inserir dados de pagamento.</td>
    </tr>
</table>

------

### Casos de Solicitação de Compra - Visão do cliente

<table>
    <tr>
        <td><b>Identificador</b></td>
        <td>UC001</td>
    </tr>
    <tr>
        <td><b>Nome</b></td>
        <td>Comprar licença</td>
    </tr>
    <tr>
        <td><b>Atores</b></td>
        <td>Cliente</td>
    </tr>
    <tr>
        <td><b>Sumário</b></td>
        <td>Cliente busca um produto e realiza a comrpa de uma assinatura</td>
    </tr>
    <tr>
        <td><b>Complexidade</b></td>
        <td>Média</td>
    </tr>
    <tr>
        <td><b>Pré-condições</b></td>
        <td>Cliente com sessão de uso aberta válida e forma de pagamento válida</td>
    </tr>
    <tr>
        <td><b>Pós-condição</b></td>
        <td>Banco de dados é atualizade com informações da assinatura, email de compra e venda realizada são enviados</td>
    </tr>
    <tr>
        <td><b>Pontos de Inclusão</b></td>
        <td>Pesquisar produto</td>
    </tr>
    <tr>
        <td><b>Pontos de Extensão</b></td>
        <td>Não há</td>
    </tr>
</table>

