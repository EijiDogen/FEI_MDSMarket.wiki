### Atores
Principal: Broker<br>
Secundário: Cliente

### Sumário
Processo automatizado onde a carteira do cliente é atualizada quando o Broker confirma a negociação.

### Pós-Condições
Carteira do cliente atualizada pelo Market.
 
### Pré-Condições
Uma ordem de compra/venda precisa ter sido executada pelo Broker.

##
### Fluxo Principal 

1. Broker envia confirmação sobre ordem de compra/venda executado
2. Sistema acessa a carteira do cliente.
3. Sistema atualiza carteira do cliente com dinheiro/ações.
4. Sistema notifica cliente via aplicativo.
5. Caso de uso é encerrado.