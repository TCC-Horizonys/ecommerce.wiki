## AdminController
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
## ProdutoController
## UsuarioController
## PedidoController
