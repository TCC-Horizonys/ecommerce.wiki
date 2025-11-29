## AdminController
<img width="672" height="242" alt="image" src="https://github.com/user-attachments/assets/1d1cc7a4-dcbd-4041-8e46-3814c447002f" />
<img width="785" height="430" alt="image" src="https://github.com/user-attachments/assets/8183088f-61da-42b6-909a-386d6cf49f10" />
<img width="767" height="379" alt="image" src="https://github.com/user-attachments/assets/0cd6282c-11f6-4f78-b0e1-5cb9b74a8174" />
<img width="558" height="370" alt="image" src="https://github.com/user-attachments/assets/1224dc53-7531-440b-a9ee-2198f5a1cd63" />
<br> Esse controller é o responsável por gerenciar os pedidos na área administrativa do sistema.<br>

* Ele recebe um IPedidoRepository via injeção de dependência e guarda esse repositório em _pedidoRepository, além de definir um tamanho de página fixo (pagTam = 8) para a paginação. A rota do controller é configurada para funcionar dentro de /Admin/, ou seja, ele é acessado apenas pelo painel admin.

* Na ação Index, ele busca todos os pedidos no repositório, calcula o total de páginas com base no número de pedidos e no tamanho de página, ajusta o índice da página quando necessário e monta uma lista paginada usando Skip/Take. Em seguida, ele envia para a view a lista de pedidos da página atual, o índice da página (PagIndex) e o total de páginas (TotalPag) via ViewData.

* Na ação Detalhes, ele recebe o id do pedido, busca esse pedido completo (com itens e produtos) pelo repositório e, se não encontrar nada, redireciona para a listagem. Quando o pedido existe, ele verifica o UsuarioId associado, busca todos os pedidos desse mesmo usuário, conta quantos pedidos ele já fez e armazena esse número em ViewBag.NumPedidos para exibição na tela de detalhes. Por fim, retorna a view com o pedido carregado.

* Na ação Editar (POST), ele recebe o id do pedido e o novo status_Pedido, busca o pedido pelo id para validar se ele existe e, se o status foi informado, chama o repositório para atualizar o status desse pedido no banco de dados. Depois da atualização, ele redireciona de volta para a tela de Detalhes do próprio pedido, já com o novo status aplicado.

## CarrinhoController

## HomeController
<img width="593" height="317" alt="image" src="https://github.com/user-attachments/assets/b99e9e8a-f6a6-46f8-b84a-5f9624a78e20" />
<img width="823" height="267" alt="image" src="https://github.com/user-attachments/assets/e40dc4d3-2448-474a-ba6f-f32415ea5d99" />
<br>Esse controller é o controlador principal da parte pública do site.<br>

* Ele recebe um IProdutoRepository via injeção de dependência no construtor e armazena em _produtoRepository, que é usado para acessar os dados de produtos no banco.
* Na ação Index, ele chama TodosProdutos() no repositório para buscar todos os produtos cadastrados e envia essa lista para a view, que representa a página inicial da loja.
* A ação Privacy simplesmente retorna a view de política de privacidade, uma página estática.
* A ação Error cria um ErrorViewModel com o RequestId da requisição atual e retorna a view de erro. Ela está anotada com [ResponseCache(... NoStore = true)] para garantir que a página de erro não seja cacheada.

## LojaController
<img width="648" height="203" alt="image" src="https://github.com/user-attachments/assets/e7931f8e-206e-4808-8ce0-f18496a592f7" />
<img width="560" height="379" alt="image" src="https://github.com/user-attachments/assets/9e761d90-b4f3-46e1-8387-858ce8933e1e" />
<img width="694" height="313" alt="image" src="https://github.com/user-attachments/assets/7bb4a08a-dd48-44fe-9614-629604e92a4a" />

<br>Esse controller é o responsável pela parte de listagem e navegação de produtos dentro da loja.<br>

* Ele recebe um IProdutoRepository via injeção de dependência e armazena em _produtoRepository, que é utilizado para buscar os produtos e as categorias no banco. Também define um tamanho fixo de página (pagTam = 8**) para fazer paginação na listagem.

* Na ação Index, ele chama ProdutosOrdenados() no repositório para buscar os produtos já ordenados (por exemplo, por nome, categoria ou outro critério definido no repositório). Em seguida, aplica a paginação com base no parâmetro pagIndex, calcula o total de páginas e monta a lista de produtos da página atual usando Skip/Take. Por fim, envia para a view a lista de produtos paginados, o índice da página (PagIndex) e o total de páginas (TotalPag) via ViewData.

* Na ação Detalhes, ele recebe o id do produto, busca o produto correspondente com ProdutosPorId(id) e, se não encontrar nada, redireciona para a ação Index. Quando o produto existe, retorna a view com esse produto carregado, que será exibido na tela de detalhes.

* Na ação Filtro, ele chama ObterCategoriasTipos() no repositório para buscar as categorias e tipos de produtos disponíveis e retorna esses dados para a view. Essa tela é utilizada para exibir as opções de filtro da loja (por exemplo, filtrar por categoria, tipo de produto etc.).

## ProdutoController
## UsuarioController
## PedidoController
