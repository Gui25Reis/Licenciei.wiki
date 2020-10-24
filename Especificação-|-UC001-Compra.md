## 1. Definir com o Grupo o caso de uso que ficará sob responsabilidade de cada membro do Grupo. Escolher casos de uso que tenha relação com a parte principal do negócio (ou seja que agregue um valor ao negócio).

* Eduardo Benitez de Siqueira - 31916661 - Compra
* Guilherme Santiago Reis - 31920918 - Atualizar dados de um produto

## 3. Esquematize como seria a interação entre o ator(es) envolvido(s) e o caso de uso. Faça um rascunho no papel dessa interação, quais são as coisas que devem acontecer para que o Ator(es) atinjam a meta de negócio 

![BPMN - Compra](https://github.com/Gui25Reis/Licenciei/blob/master/_diagramas/_usuario-compra/Usuario%20-%20Compra%20v2.png)

## 4. Descreva o fluxo principal dessa interação (caminho feliz - sequência de passos do cenário que leva o Ator(es) atingir a meta)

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

![Tabela 1](https://github.com/Gui25Reis/Licenciei/blob/master/_fluxos/UC001%20-%20Fluxo%20Principal.png)


## 5. Descreva os fluxos alternativos dessa interação (cenários descrevem formas alternativas de comportamento do sistema, ou pode descrever falhas ou casos de exceção)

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

![Tabela 2](https://github.com/Gui25Reis/Licenciei/blob/master/_fluxos/UC001%20-%20Fluxo%20Alternativo.png)
 
## 6. Descreva Pré-condição - estado que o sistema deve estar para aquele caso de uso se realizar
## 7. Descreva a Pós-condição - Estado que o sistema deve estar quando o caso de uso se encerra              
## 8. Preenche as informações gerais do caso de uso - Nome, Atores envolvidos, descrição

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

![Tabela 3](https://github.com/Gui25Reis/Licenciei/blob/master/_fluxos/UC001%20-%20Tabela%20Descritiva.png)

