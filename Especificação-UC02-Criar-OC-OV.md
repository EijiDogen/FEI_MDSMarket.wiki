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

1. Cliente inicia o processo de compra/venda através da página de acesso.
2. Sistema requisita informações do usuário.
   - Nome completo
   - Endereço
   - CPF
   - Telefone
   - e-mail
3. Cliente preenche os campos para sua identificação.
4. Sistema confirma que esse cliente ainda não está cadastrado no sistema.
5. Sistema requisita foto do documento de identidade.
6. Usuário faz upload da foto.
7. Sistema realiza upload de fotos para um servidor e pede por aprovação de um funcionário para prosseguir o cadastro.
8. Funcionário valida e aprova as fotos.
9. Sistema confirma o registro do usuário e informa ao usuário via e-mail que o cadastro foi bem sucedido.
10. O cliente confirma que conclui o cadastro, encerrando o caso de uso.

##
### Fluxo de exceção
4a. Sistema descobre que esse cliente já está registrado e não pode prosseguir com o cadastro.<br>
4a2. Sistema mostra uma mensagem de erro, e o cliente retorna ao passo 1.

8a. Funcionário não aprova a foto devido a ilegibilidade ou os dados não conferem<br>
8a2. Sistema mostra uma mensagem de erro, e o cliente retorna ao passo 1.