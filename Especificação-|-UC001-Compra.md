### Especificação do processo de Compra

* Aluno: Eduardo Benitez de Siqueira - 31916661 - Compra

![BPMN - Compra](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas-de-uso/_usuario-compra/Usuario%20-%20Compra%20v3.png)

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
        <td>1. Cliente pesquisa por licença.</td>
        <td>2. Sistema retorna lista de licenças pertinentes a busca feita pelo usuário.</td>
    </tr>
    <tr>
        <td>3. Cliente solicita detalhes da licença.</td>
        <td>4. Sistema exibe página com mais detalhes da licença.</td>
    </tr>
    <tr>
        <td>5. Cliente adiciona licença ao carrinho.</td>
        <td rowspan="2">7. Sistema exibe página de pagamento</td>
    </tr>
    <tr>
        <td>6. Cliente finaliza pedido.</td>
    </tr>
    <tr>
        <td rowspan="3">8. Cliente insere dados de pagamento.</td>
        <td>9. Sistema valida os dados.</td>
    </tr>
    <tr>
        <td>10. Sistema atualiza o banco de dados com as informações da assinatura.</td>
    </tr>
    <tr>
        <td>11. Sistema envia email para o comprador e para o comprador e para o vendedor sobre a compra/venda.</td>
    </tr>
</table>

------

### Fluxo Alternativo

<table>
    <tr>
        <th colspan="2">Fluxo Alternativo - Passo 8 - Dados de pagamento inválidos</th>
    </tr>
    <tr>
        <th>Ações do Ator.</th>
        <th>Ações do Sistema.</th>
    </tr>
    <tr>
        <td rowspan="2"></td>
        <td>10. Sistema exibe mensagem informando que os dados inseridos são inválidos.</td>
    </tr>
    <tr>
        <td>11. Retorna para a página de inserir dados de pagamento.</td>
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
        <td>Cliente pesquisa por um produto e realiza a compra de uma licença</td>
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
        <td>Banco de dados é atualizado com informações da assinatura, email de compra e venda realizada são enviados</td>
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

