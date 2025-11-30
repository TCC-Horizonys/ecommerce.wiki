- Esta seção descreve as views da aplicação e como elas se encaixam nos principais fluxos: loja, carrinho, conta do usuário e área administrativa.

## Views por módulo

### AdminPedido

* Views/AdminPedido/Index.cshtml
  Renderizada por AdminPedidoController.Index.
  Exibe a lista de pedidos para o administrador, com paginação e acesso aos detalhes de cada pedido.

* Views/AdminPedido/Detalhes.cshtml
  Renderizada por AdminPedidoController.Detalhes(int id).
  Mostra todas as informações de um pedido (dados do cliente, endereço, itens, totais) e permite alterar o status do pedido a partir da própria tela.


### Carrinho

* Views/Carrinho/Index.cshtml
  Renderizada por CarrinhoController.Index.
  Exibe o carrinho atual do usuário: itens, quantidades, subtotal e taxa de entrega calculados a partir dos itens armazenados em cookie.

* Views/Carrinho/Infos.cshtml
  Renderizada por CarrinhoController.Infos.
  Tela de checkout, onde o usuário:

  * escolhe ou cadastra endereço de entrega,
  * escolhe ou cadastra cartão,
  * seleciona o método de pagamento,
  * visualiza o resumo do pedido antes de finalizar.

* Views/Carrinho/Pix.cshtml
  Renderizada por CarrinhoController.Pix(int pedidoId).
  Mostra as informações de pagamento via Pix, incluindo o código gerado e o tempo de expiração, além do resumo dos itens e do valor total.

* Views/Carrinho/ConfirmarCartao.cshtml
  Renderizada por CarrinhoController.ConfirmarCartao(int pedidoId).
  Mostra o resumo do pedido quando o pagamento é por cartão e permite a confirmação final antes da gravação do pagamento.

* Views/Carrinho/confirmPag.cshtml
  Renderizada por CarrinhoController.ConfirmPag(int pedidoId).
  Tela de confirmação de pagamento concluído, usada como etapa final do fluxo de compra antes de redirecionar o usuário para a Home.

---

### Loja

* Views/Loja/Index.cshtml
  Renderizada por LojaController.Index(int pagIndex).
  Lista os produtos da loja para o usuário final, com paginação, normalmente servindo como vitrine principal da loja.

* Views/Loja/Detalhes.cshtml
  Renderizada por LojaController.Detalhes(int id).
  Exibe os detalhes de um produto específico (informações, descrição, estado de conservação, imagens) e serve como ponto para adicionar o item ao carrinho.

* Views/Loja/Filtro.cshtml
  Renderizada por LojaController.Filtro.
  Tela para navegação de produtos usando filtros por categoria e tipo, baseada nas informações retornadas pelo repositório de produtos.

---

### Produto (administração de produtos)

* Views/Produto/Index.cshtml
  Renderizada por ProdutoController.Index.
  Listagem administrativa de produtos, com:

  * busca por texto (nome ou categoria),
  * ordenação por diferentes colunas (id, nome, categoria, preço etc.),
  * paginação dos resultados.

* Views/Produto/Criar.cshtml
  Renderizada por ProdutoController.Criar (GET/POST).
  Formulário para cadastro de novos produtos, incluindo upload de uma ou mais imagens. As imagens são salvas em disco e relacionadas ao produto na tabela ProdutoImagens.

* Views/Produto/Editar.cshtml
  Renderizada por ProdutoController.Editar(int id) (GET/POST).
  Permite editar os dados de um produto existente e gerenciar as imagens associadas (incluir novas imagens e remover imagens já cadastradas).

---

### Home

* Views/Home/Index.cshtml
  Renderizada por HomeController.Index.
  Página inicial da aplicação, usada como entrada principal da vitrine de produtos.

* Views/Home/Privacy.cshtml
  Renderizada por HomeController.Privacy.
  Página de política de privacidade do site.

---

### Usuario

* Views/Usuario/Login.cshtml
  Renderizada por UsuarioController.Login (GET/POST).
  Tela onde o usuário informa e-mail e senha. Se as credenciais forem válidas, a controller autentica o usuário, grava os dados básicos na sessão (id, nome, e-mail, tipo) e redireciona para a Home.

* Views/Usuario/Registrar.cshtml
  Renderizada por UsuarioController.Registrar (GET/POST).
  Tela de cadastro de usuário. Envia os dados para o repositório UsuarioRepository.RegistrarUsuario, que cria o registro no banco. Em caso de sucesso, o usuário já fica logado na sessão e é redirecionado para a Home.

* Views/Usuario/Perfil.cshtml
  Renderizada por UsuarioController.Perfil (GET/POST).
  Exibe os dados do perfil do usuário logado (nome, e-mail, CPF, telefone, tipo) e permite atualizar essas informações. A controller valida o modelo e chama UsuarioRepository.AtualizarPerfil para gravar as mudanças.

* Views/Usuario/Senha.cshtml
  Renderizada por UsuarioController.Senha (GET/POST).
  Tela para alteração de senha. O usuário informa a senha atual e a nova senha; a controller valida a senha atual e, se estiver correta, chama UsuarioRepository.AtualizarSenha para atualizar o registro na base.

---

### UsuarioPedido

* Views/UsuarioPedido/Index.cshtml
  Normalmente renderizada por UsuarioPedidoController.Index(int pagIndex).
  Lista os pedidos do usuário atualmente logado, com paginação. Os pedidos são carregados através de PedidoRepository.ObterPedidosDoUsuario, mostrando data, valor e status de cada pedido.

* Views/UsuarioPedido/Detalhes.cshtml
  Renderizada por UsuarioPedidoController.Detalhes(int id).
  Mostra os detalhes de um pedido específico do usuário: itens, quantidade, valores, status e método de pagamento utilizado.

---

### Shared

* Views/Shared/_Layout.cshtml
  Layout principal da aplicação. Define a estrutura base da página (cabeçalho, conteúdo, rodapé) e inclui os arquivos de estilo e script. Todas as views principais são renderizadas dentro deste layout.

## Fluxos principais

### 1. Fluxo de compra do usuário

1. O usuário acessa a aplicação pela HomeController.Index ou diretamente pela LojaController.Index, onde visualiza a lista de produtos.
2. Ao escolher um item, é direcionado para LojaController.Detalhes, que exibe as informações do produto e permite adicionar o item ao carrinho.
3. A ação CarrinhoController.Adicionar atualiza o carrinho, armazenando os itens em cookies.
4. CarrinhoController.Index exibe o carrinho atual com itens, subtotal e taxa de entrega.
5. Ao prosseguir, o usuário é direcionado para CarrinhoController.Infos, onde:

   * seleciona ou cadastra um endereço,
   * seleciona ou cadastra um cartão,
   * escolhe o método de pagamento (Pix ou cartão),
   * revisa o resumo do pedido.
6. CarrinhoController.FinalizarPedido grava o pedido no banco, monta os itens e direciona o fluxo para:

   * CarrinhoController.Pix, quando o pagamento é via Pix, ou
   * CarrinhoController.ConfirmarCartao, quando o pagamento é via cartão.
7. Após a confirmação do pagamento nas ações ConfirmarPagamento (Pix) ou ConfirmarPagamentoCartao (cartão), o usuário passa pela tela de confirmação (confirmPag.cshtml) ou é redirecionado para a Home com a mensagem de sucesso.

---

### 2. Fluxo administrativo de pedidos

1. O administrador acessa AdminPedidoController.Index, que usa a view Views/AdminPedido/Index.cshtml para listar todos os pedidos com paginação e filtros.
2. Ao selecionar um pedido, o sistema chama AdminPedidoController.Detalhes(int id) e renderiza a view Detalhes.cshtml.
3. Nessa tela de detalhes:

   * são exibidos os dados completos do pedido (cliente, endereço, itens, valores e status),
   * o administrador pode alterar o status do pedido através de um formulário/modal, que envia um POST para AdminPedidoController.Editar para atualizar o status no banco.

---

### 3. Fluxo administrativo de produtos

1. A gestão de produtos começa em ProdutoController.Index, que renderiza Views/Produto/Index.cshtml e lista os produtos com busca, ordenação e paginação.
2. Para criar um novo produto, o administrador utiliza ProdutoController.Criar, que renderiza a view Criar.cshtml. O formulário envia os dados do produto e as imagens, que são salvos no banco e no disco.
3. Para editar um produto existente, o administrador acessa ProdutoController.Editar(int id), que renderiza a view Editar.cshtml, permitindo:

   * atualizar os campos do produto,
   * adicionar novas imagens,
   * remover imagens relacionadas usando a ação RemoverImagem.
4. A exclusão de um produto é feita pela ação ProdutoController.Deletar(int id), que remove o registro na tabela de produtos e, em conjunto com a lógica do controller, também remove os arquivos físicos das imagens associadas.

---

Se quiser, depois dá para colocar uma seção de visão geral da arquitetura (Controllers → Repositories → Views) antes dessa explicação de views, mas esse texto aqui já documenta bem o comportamento de cada tela e os principais fluxos.
