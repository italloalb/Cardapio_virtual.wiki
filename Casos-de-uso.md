## UC00 - Cadastrando produtos

## UC01 - Fazendo Registro/Login
Ao sentar-se na mesa, a primeira tela vista pelo cliente no terminal de mesa será a de fazer seu cadastro ou login no sistema do cardápio virtual, o login é necessário dentre outras funções identificar cada cliente e facilitar o processo de pagamento atribuindo cada pedido ao seu respectivo solicitante. O processo de cadastro é feito com o nome do cliente, nome de usuário e o cpf do cliente.

## UC02 - Realizando pedido

### Ator principal:
Clientes do King's Restaurante.

### Pré condições:

* Para que um novo cliente possa ter acesso ao sistema e realizar seus pedidos, o sistema de cardápio da sua mesa deve está disponível, não contendo nenhum pedido em aberto.
* O cliente deve ser identificado por meio de login.
* Cada alimento disponível no cardápio virtual deve ser previamente cadastrado de acordo com a UC00 e cada item necessário para a perfeita entrega do alimento está disponível em estoque.

### Garantia de Sucesso(Pós-Condições):
Os dados do pedido serão armazenados no sistema e enviados para preparo, o status do pedido ficará em "Aguardando preparo". 

### Cenário de Sucesso Principal:

1. O cliente acessa o terminal localizado em sua mesa e realiza o cadastro ou o login (de acordo com a UC01), e escolhe o alimento desejado no sistema.
2. O sistema mostra toda a descrição do alimento como: imagens, quantidade, ingredientes que montam o alimento em seu padrão e valor.
3. O sistema apresenta também opções para o cliente montar o pedido de acordo com seu gosto, opções como: forma de preparo, e ingredientes opcionais disponíveis para o alimento especifico escolhido.
4. O cliente preenche todos campos necessários para realizar o pedido do alimento selecionado.
5. O sistema mostra o resumo do pedido e solicita a confirmação.
6. O cliente confirma o pedido.
7. O sistema apresenta o status do preparo do pedido e o tempo máximo para seu preparo. 

### Fluxos Alternativos: 
1. A qualquer momento antes que o status do pedido seja "Preparando pedido" o cliente pode desistir do pedido, cancelar a operação.
2. A qualquer momento antes que o status do pedido seja "Preparando pedido" o cliente pode altera-lo, editar pedido.
3. Se o tempo máximo para o preparo do pedido for excedido o cliente terá a opção de cancelar o pedido.
4. Caso falte algum item para seu perfeito preparo, o pedido será cancelado e informado pelo sistema.

## UC03 - REALIZANDO PAGAMENTO

### Ator principal:
* Clientes King's Restaurante;
* Caixa.

### Ator de suporte:
Sistema de autorização de pagamento.

### Pré condições:
* Cliente deve está em seu login na mesa.
* Mesa deve possuir pedidos pedidos a pagar.

### Garantia de sucesso(Pós-condições):
* mesa deve possuir pedidos incluídos pelo UC02 e terem seu "preparo finalizado", ou deve possuir outros produtos incluídos pelo cliente.

### Cenário de Sucesso principal:
1. Cliente seleciona a opção de pagamento no monitor do cliente;
2. Monitor mostra os produtos consumidos pelo cliente, valor de cada item, total a pagar e forma de pagamento;
3. Cliente seleciona a opção de pagamento com cartão;
4. Cliente escolhe a opção crédito ou débito;
5. Cliente insere cartão no leitor de cartão;
6. Cliente digita a senha no leitor de cartão;
7. Tela do cliente retorna mensagem de pagamento aprovado;
8. Cliente retira o cartão do leitor;
9. Tela do cliente apresenta mensagem de pagamento realizado com sucesso.

### Fluxos alternativos:
* Se o cliente escolher a opção de pagar com dinheiro, a tela do cliente envia mensagem para o sistema
do caixa, que solicita ao garçom ir a mesa, caixa informa o valor recebido em dinheiro e devolve o troco
ao cliente, se houver.
* Se o cliente escolher pagar em dinheiro e cartão, o cliente seleciona a opção débito ou crédito, informa
o valor que será pago no cartão, insere o cartão, digita a senha, retira o cartão e vai para o fluxo do cenário
alternativo de pagamento com dinheiro.
* Se o cartão do cliente não aprovar o pagamento, o cliente pode passar outro cartão ou mudar a forma de pagamento
para pagar com dinheiro.
* Se na conferência dos pedidos o cliente identificar itens não consumidos, o sistema do caixa com a autorização
do gerente retira o item não consumido e envia atualização dos pedidos para tela do cliente.