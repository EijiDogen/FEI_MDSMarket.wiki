### Atores
Principal: Cliente<br>
Secundário: Broker

### Sumário
Processo de transferência de dinheiro entre o FEI MDSMarket e o banco de escolha do cliente.

### Pós-Condições
Broker recebe pedidos de compra ou venda de ações.
 
### Pré-Condições
Cliente deve estar na página de compra ou venda de ações

##
### Fluxo Principal 

1. Cliente inicia o processo de transferência de dinheiro.
2. Cliente abre carteira.
3. Sistema informa o atual saldo e ações possíveis.
4. Cliente escolhe transferir dinheiro do saldo para banco.
5. Sistema pede informações da conta de banco.
6. Cliente informa conta de banco.
7. Sistema transfere dinheiro para conta de banco do cliente.
8. Sistema notifica cliente sobre transferência concluída via e-mail.
9. Caso de uso encerrado.

##
### Fluxo alternativo
4a. Cliente escolhe transferir dinheiro do banco para saldo.<br>
4a2. Sistema requisita valor a ser transferido.<br>
4a3. Cliente informa o valor a ser transferido.<br>
4a4. Sistema retorna um boleto para o cliente pagar.<br>
4a5. Cliente paga o boleto.<br>
4a6. Sistema confirma o pagamento e adiciona crédito ao saldo do cliente.<br>
4a7. Caso de uso encerrado.<br>