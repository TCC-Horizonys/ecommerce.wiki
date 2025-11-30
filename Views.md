- Esta seção descreve as views da aplicação e como elas se encaixam nos principais fluxos: loja, carrinho, conta do usuário e área administrativa.

## Views do Ecommerce

### AdminPedido

* **Views/AdminPedido/Index.cshtml**
  Renderizada por AdminPedidoController.Index.
  Exibe a lista de pedidos para o administrador, com paginação e acesso aos detalhes de cada pedido.

* **Views/AdminPedido/Detalhes.cshtml**

  Renderizada por AdminPedidoController.Detalhes(int id).
  Mostra todas as informações de um pedido (dados do cliente, endereço, itens, totais) e permite alterar o status do pedido a partir da própria tela.


### Carrinho

* **Views/Carrinho/Index.cshtml**
<img width="800" height="457" alt="image" src="https://github.com/user-attachments/assets/8d70b1ce-a0b3-4d1a-9a2b-f5a723a6756c" />

  Renderizada por CarrinhoController.Index.
  Exibe o carrinho atual do usuário: itens, quantidades, subtotal e taxa de entrega calculados a partir dos itens armazenados em cookie.

* **Views/Carrinho/Infos.cshtml**
  Renderizada por CarrinhoController.Infos.
  Tela de checkout, onde o usuário:

  * escolhe ou cadastra endereço de entrega,
  * escolhe ou cadastra cartão,
  * seleciona o método de pagamento,
  * visualiza o resumo do pedido antes de finalizar.

* **Views/Carrinho/Pix.cshtml****
<img width="484" height="171" alt="image" src="https://github.com/user-attachments/assets/7ac90542-d2ae-46ae-97d7-f708b76e29e1" />

  Renderizada por CarrinhoController.Pix(int pedidoId).
  Mostra as informações de pagamento via Pix, incluindo o código gerado e o tempo de expiração, além do resumo dos itens e do valor total.

* **Views/Carrinho/ConfirmarCartao.cshtml**
<img width="566" height="502" alt="image" src="https://github.com/user-attachments/assets/1efa380a-0afc-409c-b257-b4fdc9b15509" />

  Renderizada por CarrinhoController.ConfirmarCartao(int pedidoId).
  Mostra o resumo do pedido quando o pagamento é por cartão e permite a confirmação final antes da gravação do pagamento.

* **Views/Carrinho/confirmPag.cshtml**
  Renderizada por CarrinhoController.ConfirmPag(int pedidoId).
  Tela de confirmação de pagamento concluído, usada como etapa final do fluxo de compra antes de redirecionar o usuário para a Home.



### Loja

* **Views/Loja/Index.cshtml**
  Renderizada por LojaController.Index(int pagIndex).
  Lista os produtos da loja para o usuário final, com paginação, normalmente servindo como vitrine principal da loja.

* **Views/Loja/Detalhes.cshtml**
  Renderizada por LojaController.Detalhes(int id).
  Exibe os detalhes de um produto específico (informações, descrição, estado de conservação, imagens) e serve como ponto para adicionar o item ao carrinho.

* **Views/Loja/Filtro.cshtml**
  Renderizada por LojaController.Filtro.
  Tela para navegação de produtos usando filtros por categoria e tipo, baseada nas informações retornadas pelo repositório de produtos.
<img width="756" height="265" alt="image" src="https://github.com/user-attachments/assets/e3d49ba8-673a-4d13-a3ae-1ab84050af87" />



### Produto (administração de produtos)

* **Views/Produto/Index.cshtml**
  Renderizada por ProdutoController.Index.
  Listagem administrativa de produtos, com:

  * busca por texto (nome ou categoria),
  * ordenação por diferentes colunas (id, nome, categoria, preço etc.),
  * paginação dos resultados.

* **Views/Produto/Criar.cshtml**
  Renderizada por ProdutoController.Criar (GET/POST).
  Formulário para cadastro de novos produtos, incluindo upload de uma ou mais imagens. As imagens são salvas em disco e relacionadas ao produto na tabela ProdutoImagens.

* **Views/Produto/Editar.cshtml**
  Renderizada por ProdutoController.Editar(int id) (GET/POST).
  Permite editar os dados de um produto existente e gerenciar as imagens associadas (incluir novas imagens e remover imagens já cadastradas).


### Home

* **Views/Home/Index.cshtml**
<img width="734" height="389" alt="image" src="https://github.com/user-attachments/assets/d700815a-7f59-4fd9-baaf-e551e152cbfd" />

  Renderizada por HomeController.Index.
  Página inicial da aplicação, usada como entrada principal da vitrine de produtos.

* **Views/Home/Privacy.cshtml**
  Renderizada por HomeController.Privacy.
  Página de política de privacidade do site.


### Usuario

* **Views/Usuario/Login.cshtml**
<img width="531" height="342" alt="image" src="https://github.com/user-attachments/assets/7cfc09d6-5310-4b64-88dc-989714e62413" />

  Renderizada por UsuarioController.Login (GET/POST).
  Tela onde o usuário informa e-mail e senha. Se as credenciais forem válidas, a controller autentica o usuário, grava os dados básicos na sessão (id, nome, e-mail, tipo) e redireciona para a Home.

* **Views/Usuario/Registrar.cshtml**
  Renderizada por UsuarioController.Registrar (GET/POST).
  Tela de cadastro de usuário. Envia os dados para o repositório UsuarioRepository.RegistrarUsuario, que cria o registro no banco. Em caso de sucesso, o usuário já fica logado na sessão e é redirecionado para a Home.

* **Views/Usuario/Perfil.cshtml**
  Renderizada por UsuarioController.Perfil (GET/POST).
  Exibe os dados do perfil do usuário logado (nome, e-mail, CPF, telefone, tipo) e permite atualizar essas informações. A controller valida o modelo e chama UsuarioRepository.AtualizarPerfil para gravar as mudanças.

* **Views/Usuario/Senha.cshtml**
  Renderizada por UsuarioController.Senha (GET/POST).
  Tela para alteração de senha. O usuário informa a senha atual e a nova senha; a controller valida a senha atual e, se estiver correta, chama UsuarioRepository.AtualizarSenha para atualizar o registro na base.


### UsuarioPedido

* **Views/UsuarioPedido/Index.cshtml**
  Normalmente renderizada por UsuarioPedidoController.Index(int pagIndex).
  Lista os pedidos do usuário atualmente logado, com paginação. Os pedidos são carregados através de PedidoRepository.ObterPedidosDoUsuario, mostrando data, valor e status de cada pedido.

* **Views/UsuarioPedido/Detalhes.cshtml**
  Renderizada por UsuarioPedidoController.Detalhes(int id).
  Mostra os detalhes de um pedido específico do usuário: itens, quantidade, valores, status e método de pagamento utilizado.

### Shared

* **Views/Shared/_Layout.cshtml**
  Layout principal da aplicação. Define a estrutura base da página (cabeçalho, conteúdo, rodapé) e inclui os arquivos de estilo e script. Todas as views principais são renderizadas dentro deste layout.
<img width="762" height="231" alt="image" src="https://github.com/user-attachments/assets/ddf5db32-27d5-4a05-8892-7c4e609d1ccc" />


