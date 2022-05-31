Identificador: UC03

### Atores
Principal: Cliente<br>
Secundário: Broker<br>

### Sumário
Processo de cancelamento de uma ordem de compra ou de venda que o cliente se arrependeu de realizar. Para cancelar, a ordem não pode ter sido executada ainda.

### Pós-Condições
Ordem de compra/venda é cancelado.
 
### Pré-Condições
Cliente deve estar autenticado e no menu inicial.

##
### Fluxo Principal 

1. Cliente inicia o processo de cancelamento.
2. Cliente acessa a página de Ordens Pendentes.
2. Sistema retorna todas as ordens de compra e venda que ainda estão pendentes.
3. Cliente seleciona as ordens que deseja cancelar e aperta o botão de cancelamento.
4. Sistema envia pedido de cancelamento para o Broker.
5. Sistema aguarda resposta do Broker.
6. Sistema recebe confirmação de cancelamento do Broker.
7. Sistema retorna o saldo/ações que haviam sido reservados para a carteira do cliente.
8. Sistema informa cliente que o cancelamento foi realizado com sucesso.
9. Cliente confirma que recebeu a mensagem, encerrando o caso de uso.

##
### Fluxo de exceção
5a. Sistema é informado pelo Broker que a ordem já foi executada e não pode ser cancelada.<br>
5a2. Sistema informa o cliente que o cancelamento não foi possível.<br>
5a3. Cliente confirma que recebeu a mensagem, encerrando o caso de uso.<br>