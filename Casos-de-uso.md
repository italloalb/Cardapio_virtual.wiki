## UC01 - Fazendo Registro/Login
Ao sentar-se na mesa,a primeira tela vista pelo cliente no terminal de mesa será a de fazer seu cadastro ou login no sistema do cardápio virtual, o login é necessário dentre outras funções identificar cada cliente e facilitar o processo de pagamento atribuindo cada pedido ao seu respectivo solicitante. O processo de cadastro é feito com o nome do cliente, nome de usuário e o cpf do cliente.

## UC02 - Realizando pedido
Após realizar o login no terminal de mesa o cliente terá acesso aos alimentos cadastrados e disponíveis no cardápio virtual onde poderá fazer seu pedido informando o alimento desejado.

O cliente terá opções para montar seu alimento e fazer seu pedido, como:

* Adicionar ingredientes opcionais pré cadastrados (de acordo com a UC00) para o alimento específico selecionado.
* Remover ingredientes pré cadastrados (de acordo com a UC00) para o alimento específico selecionado.
* Informar a quantidade desejada para o alimento especifico selecionado.
* Informar o modo de preparo opcionais para o alimento específico desejado. Ex: carne mal ou bem passada.

Após selecionar o alimento desejado preenchendo todos os campos, o cliente envia seu pedido para o preparo e recebe-o na sua mesa.

Após o envio de seu alimento para preparo o cliente poderá observar o status de seu pedido, como o estado atual do seu pedido (Aguardando preparo, Preparando pedido e Pedido pronto), além do tempo decorrido e o tempo máximo para o preparo do alimento.


### Ator principal:
Clientes do King's Restaurante.
### Pré condições:
* Para que um novo cliente possa ter acesso ao sistema e realizar seus pedidos, o sistema de cardápio da sua mesa deve está disponível, não contendo nenhum pedido em aberto.
* Para fechar seu pedido o cliente precisa solicitar e realizar o pagamento.
* Cada alimento disponível no cardápio virtual deve ser previamente cadastrado de acordo com a UC00 e cada item necessário para a perfeita entrega do alimento está disponível em estoque.



