## UC00 - Cadastrando produtos

### Ator principal:
Gerente / Proprietário

### Pré condições:
* Para ter acesso ao sistema de controle e cadastro de produtos o usuário deve ser identificado por meio de login.
* O usuário deve ter nível de permissão necessária em seu login para cadastrar produtos.

### Garantia de Sucesso(Pós-Condições):
Os dados do cadastro do produto serão gravado no banco de dados do sistema apresentando uma mensagem de "Cadastro de produto feito com sucesso".

### Cenário de Sucesso Principal:
1. O usuário acessa o sistema desktop de cadastro realizando o login.
2. O usuário seleciona a opção "Cadastrar novo produto".
3. O sistema mostra todos os requisitos para serem preenchidos para o cadastro do produto.
4. O usuário preenche todos os campo e confirma o cadastro.

### Fluxos Alternativos:
1. O usuário tenta cadastrar um produto já existente, bloquear operação e informar ao usuário que aquele produto já está cadastrado.
2. O usuário não preenche todos os campos obrigatórios para o cadastro do produto, bloquear operação e informar ao usuário que preencha todos os campos.
3. O usuário não preenche os campos obrigatórios de forma correta, bloquear operação e informar ao usuário a forma correta e solicitar que refaça.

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
* Cliente deve ser identificado por meio de login em sua mesa.
* Mesa deve possuir pedidos a pagar.

### Garantia de sucesso(Pós-condições):
* Pagamento deve ter status "Aprovado" pelo sistema de pagamento ou ser recebido com sucesso pelo caixa.

### Cenário de Sucesso principal:
1. Cliente solicita o pagamento pelo terminal de mesa.
2. O sistema mostra os produtos consumidos pelo cliente logado, valor de cada item, total a pagar e solicita a forma de pagamento.
3. Cliente seleciona a opção de pagamento com cartão.
4. Cliente escolhe a opção crédito ou débito.
5. O sistema solicita a inserção do cartão.
6. Cliente insere cartão no leitor de cartão junto ao terminal de mesa.
7. Cliente digita a senha.
8. O sistema retorna mensagem de pagamento aprovado;
9. Cliente retira o cartão do leitor.
10. O sistema apresenta mensagem de pagamento realizado com sucesso e libera a mesa.

### Fluxos alternativos:
1. O cliente escolhe a opção dinheiro como forma de pagamento, a tela do cliente envia mensagem para o sistema
do caixa, que solicita ao garçom ir a mesa, caixa informa o valor recebido em dinheiro e devolve o troco
ao cliente, se houver.
2. O cliente escolhe dinheiro e cartão como forma de pagamento, o cliente seleciona a opção débito ou crédito, informa
o valor que será pago no cartão, insere o cartão, digita a senha, retira o cartão e vai para o fluxo do cenário
alternativo de pagamento com dinheiro.
3. Caso o pagamento não seja aprovado pelo sistema de autorização de pagamentos, o sistema informa ao cliente e solicita que refaça o pagamento utilizando outro cartão ou outra forma de pagamento.

## UC - 004 Processando pedido

### Ator principal:
Cozinheiro.

### Pré-condições: 
* pedido deve ter sido realizado pelo cliente;
* cozinha deve conter os ingredientes para preparação do prato.

### Cenário de Sucesso principal:

1. Terminal cozinha recebe o pedido;
2. Pedido chega ao primeiro lugar da fila, é marcado o início do preparo;
3. Aviso no terminal do cliente que seu pedido foi iniciado;
4. Cozinheiro marca a finalização do preparo;
5. Terminal da cozinha avisa ao sistema do caixa que o pedido está pronto;
6. Terminal do cliente sinaliza que seu pedido está concluído;
7. Garçom leva o pedido para o cliente.

### Fluxo alternativo:

1. Se no momento do preparo faltar algum ingrediente para preparo do pedido, cliente é avisado e pode escolher
outro prato ou adicionar ou substituir o ingrediente que faltou.