## CarrinhoRepository
<img width="722" height="355" alt="image" src="https://github.com/user-attachments/assets/0d0ec95b-b6ff-424c-8143-b8616bedb23a" />
<img width="569" height="323" alt="image" src="https://github.com/user-attachments/assets/84adb76c-ed58-47ed-b803-7dcea94b0850" />
<br>Essa classe é o repositório responsável por acessar no banco de dados as informações de endereços e cartões do usuário, utilizadas no carrinho.<br>

* Ela recebe a connectionString no construtor e usa MySqlConnection junto com o Dapper para executar os comandos SQL.

* O método ObterEnderecosPorUsuario busca todos os registros da tabela enderecos filtrando pelo UsuarioId e retorna uma lista de Endereco.

* O método AdicionarEndereco insere um novo registro na tabela enderecos com os dados enviados no objeto Endereco.

* O método ObterCartoesPorUsuario busca todos os cartões da tabela cartoes para um determinado usuário e retorna uma coleção de Cartao.

* O método ObterCartaoPorId busca um cartão específico pelo Id na tabela cartoes e retorna esse Cartao (ou null, se não encontrar).

* O método AdicionarCartao insere um novo registro na tabela cartoes com os dados do Cartao informado, incluindo tipo, nome do titular, número, validade, CVV e bandeira.

## PedidoRepository
<img width="806" height="457" alt="image" src="https://github.com/user-attachments/assets/4ebb98b8-542c-45af-ac3e-a263c1f80a00" />
<img width="533" height="395" alt="image" src="https://github.com/user-attachments/assets/654fd58b-b341-46fd-84c7-f389c12013d1" />
<img width="715" height="471" alt="image" src="https://github.com/user-attachments/assets/8da2ccad-aeef-4322-a8e0-1d8da9d7fa11" />
<img width="595" height="254" alt="image" src="https://github.com/user-attachments/assets/118e74c5-88d9-4d09-a027-a1d67f8c31ae" />
<img width="737" height="505" alt="image" src="https://github.com/user-attachments/assets/f73667f3-89f5-4f2f-97ed-de79d476eabf" />
<img width="612" height="377" alt="image" src="https://github.com/user-attachments/assets/d180d214-7641-4190-9c8c-a12bf8655c2a" />
<img width="714" height="494" alt="image" src="https://github.com/user-attachments/assets/410164cb-dd69-4003-9dcb-f1412b9b3681" />
<img width="549" height="506" alt="image" src="https://github.com/user-attachments/assets/289ce500-249c-449e-8767-6d873e15c700" />
<img width="747" height="398" alt="image" src="https://github.com/user-attachments/assets/db4f5b3c-1639-4554-82cb-96e2839a36d2" />
<br>Essa classe é o repositório responsável por acessar e manipular os dados de pedidos no banco MySQL.<br>

* Ela recebe a connectionString no construtor e usa MySqlConnection com Dapper para executar as consultas e comandos.

* O método AdicionarPedido grava um novo pedido na tabela pedidos (com usuário, endereço, método de pagamento, cartão, taxa, status, data e valor total), recupera o Id gerado com LAST_INSERT_ID() e, na sequência, insere cada item do pedido na tabela itensPedido, relacionando pelo PedidoId. Retorna o Id do pedido criado.

* O método ObterPedidoPorId busca um pedido específico pela tabela pedidos com base no Id, e se encontrar, carrega também os itens desse pedido na tabela itensPedido, fazendo join com produtos para popular o objeto Produto dentro de cada ItemPedido.

* O método ObterPedidosDoUsuario busca todos os pedidos de um usuário (tabela pedidos), trazendo junto o método de pagamento via join com metodosPagamento. Depois, com a lista de Ids desses pedidos, busca todos os itens correspondentes na tabela itensPedido, junta com produtos e agrupa por PedidoId, preenchendo a lista Itens de cada pedido. ObterPedidosPorUsuario apenas reutiliza essa lógica chamando ObterPedidosDoUsuario.

* O método ObterTodosPedidos carrega todos os pedidos do sistema, com uma visão mais completa para administração: ele faz joins com usuarios, enderecos, metodosPagamento e cartoes, preenchendo os objetos relacionados dentro do Pedido (Usuario, Endereco, MetodoPagamento, Cartao). Depois, assim como no método anterior, busca todos os itens em itensPedido com join em produtos, agrupa por pedido e monta a lista Itens de cada pedido.

* O método ObterPedidoPorIdAdm faz uma consulta detalhada de um único pedido para uso no painel administrativo: traz os dados do pedido, do usuário, do endereço, do método de pagamento e do cartão, e em seguida carrega os itens do pedido com join em produtos e produtoImagens, montando cada ItemPedido com Produto e sua lista de imagens. Se o ValorTotal estiver zerado, ele recalcula com base na soma dos itens mais a taxa de entrega.

* O método AtualizarStatusPagamento atualiza o status de pagamento e a data de pagamento de um pedido na tabela pedidos, retornando o número de linhas afetadas.

* O método AtualizarStatus atualiza apenas o StatusPedido de um pedido, também na tabela pedidos, usando o Id do pedido e o novo status informado.


## ProdutoRepository
<img width="619" height="505" alt="image" src="https://github.com/user-attachments/assets/07065824-b04b-48d4-bbee-016fe81ecdfa" />
<img width="519" height="267" alt="image" src="https://github.com/user-attachments/assets/8ce1449a-ff70-4616-a540-b489790847f4" />
<img width="623" height="468" alt="image" src="https://github.com/user-attachments/assets/f9165578-6149-4ffb-a843-af4589de16b3" />
<img width="640" height="490" alt="image" src="https://github.com/user-attachments/assets/78e33c8a-faaf-4a07-ae50-3977971e0234" />
<img width="380" height="324" alt="image" src="https://github.com/user-attachments/assets/a6a9008d-8685-43d3-ba73-f1f59a15f14d" />
<img width="540" height="496" alt="image" src="https://github.com/user-attachments/assets/38f1ddf2-8d04-418f-938b-459c3f81ba8b" />
<img width="667" height="510" alt="image" src="https://github.com/user-attachments/assets/bb1edc7b-f886-4f26-8c49-a0e317271905" />
<img width="666" height="515" alt="image" src="https://github.com/user-attachments/assets/4c0aa2a4-342b-47b0-a913-aff65e0143e0" />
<img width="583" height="228" alt="image" src="https://github.com/user-attachments/assets/34d6936b-3529-4fc4-8772-93326f2e6d9d" />
<br> Essa classe é o repositório responsável por acessar e manipular os dados de produtos e suas imagens no banco MySQL.<br>

* Ela recebe a connectionString no construtor e usa MySqlConnection com Dapper para executar as consultas e comandos SQL.

* O método TodosProdutos busca todos os produtos na tabela produtos, fazendo um LEFT JOIN com produtoImagens para trazer também as imagens. Ele monta um dicionário em memória para agrupar as linhas por Id de produto, preenchendo a lista de Imagens de cada Produto na ordem definida por OrdemImagem, e retorna uma lista de Produto já com suas imagens associadas.

* O método ProdutosOrdenados faz a mesma lógica de consulta e montagem de produtos com imagens, mas ordena os produtos em ordem decrescente por Id (mais recentes primeiro), mantendo a ordem das imagens por OrdemImagem.

* O método AdicionarProduto insere um novo registro na tabela Produtos dentro de uma transação, usando os campos Nome, Categoria, Descricao, Preco, EstadoConservacao e DataPedido (mapeado a partir de DataCriada no objeto). Depois de inserir o produto e recuperar o Id gerado, ele insere as imagens associadas na tabela ProdutoImagens, atribuindo o ProdutoId correto e garantindo uma ordem válida. Se alguma coisa falhar, a transação é revertida.

* O método ProdutosPorId busca um único produto com base no Id informado, também fazendo LEFT JOIN com produtoImagens e montando o objeto Produto com a lista de imagens preenchida em memória, respeitando a ordem de exibição.

* O método AtualizarProduto atualiza os campos principais do produto na tabela Produtos (Nome, Categoria, Descricao, EstadoConservacao, Preco) e depois percorre a lista de imagens: se a imagem já existe (ImagemId > 0), faz um UPDATE em ProdutoImagens; se for uma nova imagem (ImagemId == 0), faz um INSERT com ProdutoId, Url e OrdemImagem.

* O método DeletarProduto remove um produto da tabela Produtos com base no Id. A remoção física das imagens no disco e em outras tabelas associadas é tratada fora desse repositório (por exemplo, no controller).

* O método ObterCategoriasTipos consulta a tabela produtos trazendo Categoria e Tipo, filtra registros nulos/vazios, e agrupa em um dicionário onde a chave é a categoria e o valor é uma lista de tipos distintos daquela categoria, ordenados alfabeticamente. Esse método é útil para montar filtros de navegação na loja.

* O método ImagemPorId busca uma imagem específica na tabela produtoImagens pelo Id e retorna o objeto ProdutoImagem correspondente (ou null se não encontrar).

* O método DeletarImagem remove um registro de imagem da tabela produtoImagens com base no Id informado, usado quando o administrador exclui uma imagem de um produto.

## UsuarioRepository
<img width="570" height="514" alt="image" src="https://github.com/user-attachments/assets/80fbfc54-b15a-4006-b241-2c418926ebb4" />
<img width="619" height="488" alt="image" src="https://github.com/user-attachments/assets/7727e0a3-8ea5-4a89-97fc-b20923d6a955" />
<br> Essa classe é o repositório responsável por acessar e manipular os dados de usuários na base MySQL.<br>

* Ela recebe a connectionString no construtor e usa MySqlConnection junto com o Dapper para executar os comandos SQL.

* O método RegistrarUsuario verifica primeiro se já existe um usuário com o mesmo e-mail ou CPF na tabela usuarios. Se já existir, retorna null. Caso não exista, insere um novo usuário na tabela (Nome, DataNasc, Email, Senha, CPF, Telefone, Tipo), recupera o Id gerado com LAST_INSERT_ID(), atribui esse Id ao objeto Usuario, limpa o campo ConfirmarSenha e retorna o usuário criado. Se algo falhar no insert, retorna null.

* O método ObterPorEmailESenha recebe e-mail e senha, consulta a tabela usuarios com esses parâmetros e retorna o primeiro registro encontrado (ou null se não existir). É usado no fluxo de login.

* O método ObterPorId busca um usuário específico na tabela usuarios com base no Id informado e retorna o objeto Usuario correspondente (ou null, se não encontrar).

* O método AtualizarPerfil atualiza os dados de perfil do usuário na tabela usuarios (Nome, Sobrenome, Email, Telefone, CPF, Tipo) com base no Id. Ele retorna true se alguma linha foi afetada, indicando sucesso na atualização.

* O método AtualizarSenha atualiza apenas o campo Senha do usuário na tabela usuarios, também usando o Id como chave. Retorna true se a atualização foi aplicada com sucesso.

