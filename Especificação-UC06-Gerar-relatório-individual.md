### Atores
Principal: Cliente<br>
Secundário: Broker

### Sumário
Processo de busca de uma empresa para negociar ações seguido por compra ou venda de uma ação iniciada pelo Cliente e passada para o Broker realizar.

### Pós-Condições
Broker recebe pedidos de compra ou venda de ações.
 
### Pré-Condições
Cliente deve estar na página de compra ou venda de ações

##
### Fluxo Principal 

1. Sistema inicia o processo de gerar relatório individual.
2. Cliente abre página de busca de empresas.
3. Sistema requisita nome da empresa ou código.
4. Cliente informa nome da empresa ou código.
5. Sistema retorna resultado de busca de empresa.
6. Cliente seleciona a empresa da qual deseja comprar ou vender ações.
7. Sistema retorna informações do valor da ação.
8. Cliente seleciona o valor de negociação e cria pedido de compra/venda.
9. Sistema confirma que a negociação é valida.
10. Sistema envia o pedido de compra/venda para Broker.
11. Sistema informa o cliente que o pedido foi criado com sucesso.

##
### Fluxo alternativo
2a. Cliente abre portfolio.<br>
2a2. Sistema retorna todas as empresas da qual o cliente já comprou ações.<br>
2a3. Cliente avança ao passo 6.<br>

### Fluxo de exceção
5a. Sistema não encontra empresa especificada pelo cliente.<br>
4a2. Sistema mostra uma mensagem de erro, e o cliente retorna ao passo 4.

9a. Sistema não aprova a negociação devido a saldo insuficiente para compra<br>
9a2. Sistema mostra uma mensagem de erro, e o cliente retorna ao passo 8.<br>

9b. Sistema não aprova a negociação devido a número de ações insuficiente para venda<br>
9b2. Sistema mostra uma mensagem de erro, e o cliente retorna ao passo 8.<br>