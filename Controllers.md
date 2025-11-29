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
<img width="578" height="481" alt="image" src="https://github.com/user-attachments/assets/0c82bc12-c221-4f33-87d4-bf7f3a40d485" />
<img width="675" height="467" alt="image" src="https://github.com/user-attachments/assets/1ec555ac-585b-4342-87ca-a5e640fe0ad6" />
<img width="660" height="386" alt="image" src="https://github.com/user-attachments/assets/701f2533-1084-467d-9a71-daf44d1bb478" />
<img width="740" height="446" alt="image" src="https://github.com/user-attachments/assets/34843479-0561-482d-a6a5-d465483eb087" />
<img width="788" height="492" alt="image" src="https://github.com/user-attachments/assets/e1454030-ce6e-493c-a6e0-ab960290f767" />
<img width="684" height="440" alt="image" src="https://github.com/user-attachments/assets/85de4d4d-a811-4851-981a-8b4bab5a4a2f" />
<img width="706" height="522" alt="image" src="https://github.com/user-attachments/assets/2fc9bbc5-a449-443e-9705-44175614083d" />
<img width="591" height="442" alt="image" src="https://github.com/user-attachments/assets/b9288067-4da9-40b9-a0d9-4afe24a56cce" />
<img width="687" height="444" alt="image" src="https://github.com/user-attachments/assets/f6157f7d-1a0b-4ec7-aadf-9adcd80ef5b9" />
<img width="510" height="374" alt="image" src="https://github.com/user-attachments/assets/cbf15fae-6458-4d4a-90de-d518db04a93c" />
<img width="493" height="500" alt="image" src="https://github.com/user-attachments/assets/63f0e92d-4c72-485e-8d12-7af3de217ae2" />

<br>Esse controller é o responsável por todo o fluxo de carrinho e fechamento de pedido da loja.<br>

* Ele recebe IProdutoRepository, IPedidoRepository e CarrinhoRepository por injeção de dependência. Usa o AuxiliarCarrinho para ler e salvar o carrinho em cookies, e usa a Session para identificar o usuário logado quando precisa de endereços, cartões ou finalizar o pedido.

* Na ação Index ele monta a visão básica do carrinho: carrega os itens a partir dos cookies, garante que cada item tenha uma imagem, calcula subtotal e taxa de entrega fixa, e devolve um modelo Carrinho para a view.

* Na ação Infos (GET) ele exige que o usuário esteja logado (verifica UsuarioId na Session). Depois carrega novamente os itens do carrinho, calcula subtotal e taxa de entrega, busca no banco os endereços e cartões já cadastrados do usuário e monta um Carrinho com itens, lista de endereços, lista de cartões e objetos vazios para NovoEndereco e NovoCartao. Essa tela é o “checkout”, onde o usuário escolhe endereço e pagamento.

* Na ação Adicionar ele recebe o id do produto, valida se o produto existe, lê o carrinho atual, soma a quantidade do produto no mapa de itens e salva tudo de volta em cookie. No final redireciona para Index ou Infos conforme o parâmetro next, permitindo adicionar produtos tanto da listagem quanto do checkout.

* Na ação FinalizarPedido ele fecha o pedido de fato. Primeiro valida se foi escolhido um método de pagamento, verifica se há usuário logado e se o carrinho possui itens. Depois trata o endereço: se não foi selecionado um endereço existente, ele verifica se o usuário preencheu algum campo, cria um novo endereço (com dados informados ou, se estiver tudo em branco, um endereço “genérico”), grava no banco e recupera o Id para associar ao pedido. Em seguida calcula subtotal, taxa de entrega, valor total (aplicando desconto de 5% para Pix), decide se haverá CartaoId ou não e cria o objeto Pedido com itens, endereço, método de pagamento e status “Aguardando Pagamento”. Tenta gravar no banco com AdicionarPedido, limpa o carrinho nos cookies e redireciona para a tela de Pix ou para a confirmação de cartão, conforme o método escolhido.

* Na ação Pix (GET) ele garante usuário logado, busca o pedido pelo id, carrega os itens desse pedido, calcula subtotal e usa a taxa e valor total do próprio pedido. Também carrega endereços e cartões do usuário e monta um Carrinho específico para a tela de pagamento Pix, incluindo método de pagamento, data de criação e data de expiração (30 minutos depois). Gera um código Pix fictício em ViewBag.CodigoPix e passa o pedidoId para a view.

* Na ação ConfirmarPagamento ele confirma o pagamento via Pix: garante usuário logado, busca o pedido, altera o status de pagamento para “Pago” e grava a DataPagamento. Se o update no banco falhar, retorna para a tela de Pix com erro; se der certo, grava mensagem de sucesso e redireciona para a Home.

* Na ação ConfirmarCartao (GET) ele monta o resumo para confirmação do pagamento com cartão: carrega o pedido, monta um Carrinho apenas com os itens do pedido, subtotal, taxa e CartaoSelecionadoId, guarda o pedidoId em ViewBag e envia para a view.

* Na ação ConfirmarPagamentoCartao ele faz a confirmação do pagamento com cartão: garante usuário logado, busca o pedido, muda o status para “Pago”, grava DataPagamento, atualiza o banco e, se tudo der certo, redireciona para a Home com mensagem de sucesso; se não, volta para ConfirmarCartao com erro.

* A ação ConfirmPag apenas recebe o pedidoId, coloca em ViewBag e retorna a view de confirmação simples.

* O método privado DetectarBandeiraCartao recebe o número do cartão, limpa para deixar só dígitos e identifica a bandeira com base em prefixos (Elo, American Express, Hipercard, Mastercard, Visa). Esse método é usado na gravação de cartões para preencher automaticamente a bandeira.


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
<img width="500" height="185" alt="image" src="https://github.com/user-attachments/assets/4b5f8f7e-0be0-4726-971a-694401620aee" />
<img width="866" height="359" alt="image" src="https://github.com/user-attachments/assets/fddfcd5c-3bfe-442e-bf98-3e1a91ec65fc" />
<img width="364" height="411" alt="image" src="https://github.com/user-attachments/assets/b40bc781-a95c-4f2b-8e01-425604359ded" />
<img width="567" height="523" alt="image" src="https://github.com/user-attachments/assets/39dc27ff-bace-428c-87d8-37fc9023b7fa" />
<img width="567" height="207" alt="image" src="https://github.com/user-attachments/assets/fadd2091-a6b0-486a-87a9-4e127a2b5b34" />
<img width="616" height="524" alt="image" src="https://github.com/user-attachments/assets/6b2f51d3-c6e4-4e29-bcf9-9451660132d8" />
<img width="752" height="482" alt="image" src="https://github.com/user-attachments/assets/ed6322d7-44f2-4b92-8175-8523b2514360" />
<img width="639" height="384" alt="image" src="https://github.com/user-attachments/assets/02352f61-ef1b-41e2-b0ef-10dcdad83d6c" />

<br>Esse controller é o responsável pelo gerenciamento de produtos na área administrativa do sistema.<br>

* Ele recebe um IProdutoRepository por injeção de dependência e usa esse repositório para listar, criar, editar e excluir produtos. Também trabalha com paginação (pagTam = 5), busca, ordenação e manipulação de arquivos de imagem no disco (wwwroot/img).

* Na ação Index ele lista os produtos para o admin. Primeiro busca todos os produtos já ordenados pelo repositório, depois aplica filtro de busca (por nome ou categoria, ignorando maiúsculas/minúsculas) se o parâmetro buscar for informado. Em seguida, aplica ordenação dinâmica com base nos parâmetros coluna e ordPor (Id, Nome, Categoria, Preco, Descricao, EstadoConservacao, DataCriada, asc/desc). Por fim, faz a paginação usando Skip/Take, calcula o total de páginas e envia para a view a lista paginada junto com PagIndex, TotalPag, buscar, coluna e ordPor via ViewData.

* A ação Criar (GET) apenas retorna a view de cadastro de produto.
Na ação Criar (POST) ele valida o modelo e garante que pelo menos uma imagem tenha sido enviada. Para cada imagem, ele salva o arquivo físico na pasta wwwroot/img com um nome único (Guid) e adiciona um registro em produto.Imagens com a url e a ordem. Depois disso, chama AdicionarProduto no repositório e redireciona para Index.

* Na ação Editar (GET) ele busca o produto pelo id e, se não encontrar, volta para Index. Caso encontre, retorna a view de edição com o produto.
Na ação Editar (POST) ele carrega o produto existente, garante que a pasta de imagens exista e parte das imagens atuais. Se tiver novas imagens no request, salva cada arquivo em wwwroot/img, gera um nome único e adiciona à coleção de ProdutoImagem mantendo a ordem. Depois atualiza o produto no banco via AtualizarProduto e redireciona para Index.

* Na ação Deletar ele busca o produto pelo id; se não existir, só redireciona para Index. Se existir, percorre as imagens associadas, monta o caminho físico para cada arquivo em wwwroot e tenta apagar do disco, tratando eventuais erros no log. Em seguida, chama DeletarProduto no repositório para remover o produto (e suas imagens) do banco e volta para Index.

* Na ação RemoverImagem ele recebe o id da imagem, busca a imagem no repositório, monta o caminho físico, tenta deletar o arquivo do disco e, em seguida, remove o registro da imagem no banco com DeletarImagem. Retorna um Json indicando sucesso ou erro, para ser usado em chamadas AJAX na tela de edição.

## UsuarioController
<img width="493" height="173" alt="image" src="https://github.com/user-attachments/assets/6c24917a-738a-4309-861d-e0ca2e43ac1e" />
<img width="636" height="491" alt="image" src="https://github.com/user-attachments/assets/7c17a372-86f0-4db9-b237-b79086f7610e" />
<img width="381" height="171" alt="image" src="https://github.com/user-attachments/assets/e401d038-4c61-4529-b94c-eea33db7b04f" />
<img width="645" height="355" alt="image" src="https://github.com/user-attachments/assets/46fb9bd4-5b09-429a-8607-3c5c9064ce88" />
<img width="499" height="341" alt="image" src="https://github.com/user-attachments/assets/d199d528-846b-4804-8b42-1c15c449d9a4" />
<img width="619" height="225" alt="image" src="https://github.com/user-attachments/assets/7bf0f5b2-3d09-485f-99b6-4a73d1b250fb" />
<img width="621" height="526" alt="image" src="https://github.com/user-attachments/assets/fc14460c-3933-4315-9e05-8530ed256f4a" />
<br>Esse controller é o responsável por todo o fluxo de autenticação e gerenciamento de dados do usuário na aplicação.<br>

* Ele recebe um UsuarioRepository por injeção de dependência e utiliza esse repositório para registrar, consultar e atualizar informações de usuários no banco. O controle de quem está logado é feito via Session, onde são armazenados Id, nome, data de nascimento, e-mail e tipo de usuário.

* Na ação Registrar (GET) ele apenas retorna a view de cadastro.
Na ação Registrar (POST) ele valida o modelo recebido, chama o repositório para registrar o usuário e trata o caso em que já existe um usuário com o mesmo e-mail ou CPF. Quando o cadastro é bem-sucedido, ele já autentica o usuário preenchendo a Session e redireciona para a Home.

* A ação Login (GET) exibe o formulário de login.
Na ação Login (POST) ele valida os dados, consulta o repositório com e-mail e senha (ObterPorEmailESenha) e, se encontrar o usuário, grava os dados na Session e redireciona para a Home. Se as credenciais não forem válidas, retorna a view com uma mensagem de erro em ViewBag.ErrorMessage.

* A ação Logout limpa toda a sessão do usuário e redireciona para a Index da Home, finalizando a sessão atual.

* Na ação Perfil (GET) ele verifica se existe um usuário logado pela Session; se não houver, redireciona para Login. Em seguida, busca o usuário pelo Id, monta um objeto Perfil com os principais dados (nome, e-mail, telefone, CPF, tipo) e envia para a view.
Na ação Perfil (POST) ele novamente confirma se há usuário logado, busca o registro no banco, remove máscara de CPF e telefone (deixando apenas dígitos), limpa e revalida o ModelState e, se tudo estiver correto, atualiza os dados no banco através de AtualizarPerfil. Após isso, exibe mensagem de sucesso ou erro em ViewBag.SuccessMessage ou ViewBag.ErrorMessage.

* A ação Senha (GET) apenas retorna a view para troca de senha, inicializando um modelo SenhaNova.
Na ação Senha (POST) ele garante que há um usuário logado, carrega o usuário pelo Id, valida o modelo, confere se a senha atual informada corresponde à senha armazenada e, se estiver correta, altera a senha no banco usando AtualizarSenha. Em caso de sucesso, redireciona para a ação Perfil; em caso de falha, retorna a view de senha com uma mensagem de erro em ViewBag.ErrorMessage.


## PedidoController
<img width="693" height="503" alt="image" src="https://github.com/user-attachments/assets/57a936ed-d750-492b-bd26-df8abc3f7407" />
<img width="466" height="172" alt="image" src="https://github.com/user-attachments/assets/4ef62a66-cd79-4e5f-b44f-2f2f26715ee0" />
<br> Esse controller é o responsável por exibir o histórico de pedidos do usuário logado e o detalhamento de cada pedido.<br>

* Na ação Index ele pega o Id do usuário a partir da Session (UsuarioId). Se não houver usuário logado ou o Id não for válido, redireciona para a Home. Com o Id válido, ele busca todos os pedidos desse usuário no repositório (ObterPedidosDoUsuario) e aplica a paginação: garante que o pagIndex nunca seja menor que 1, calcula o total de páginas com base na quantidade de pedidos e no tamanho de página (pagTam) e monta a lista de pedidos da página atual usando Skip/Take. Em seguida, envia para a view a lista paginada, o índice da página (PagIndex) e o total de páginas (TotalPag). Caso ocorra alguma exceção no processo, ele adiciona uma mensagem de erro no ModelState e retorna uma view vazia com um modelo de lista de pedidos.

* Na ação Detalhes ele recebe o id do pedido, busca o pedido completo (com itens e produtos) no repositório por meio de ObterPedidoPorIdAdm e, se não encontrar nada, redireciona para a Index. Quando o pedido existe, retorna a view com esse pedido para exibir os detalhes ao usuário.

