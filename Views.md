## Admin
### Detalhes
<img width="999" height="488" alt="image" src="https://github.com/user-attachments/assets/076d4b24-679d-4cd6-b1a7-34cb1ced3c3b" />
<img width="997" height="367" alt="image" src="https://github.com/user-attachments/assets/8fd3d8a1-4759-4a09-9260-1959c1570bd8" />
<img width="735" height="507" alt="image" src="https://github.com/user-attachments/assets/6fea7f2e-6fd2-448d-b841-29a41699ff31" />
<br>Essa view exibe os detalhes completos de um pedido para o administrador e permite alterar o status do pedido.<br>

* Mostrar os dados do pedido a partir do Model: Id, endereço de entrega, método de pagamento, status do pagamento, status do pedido e data do pedido.
* Mostrar os dados do cliente associados ao pedido: nome, e-mail e telefone, usando Model.Usuario.
* Listar todos os itens do pedido percorrendo Model.Itens, calculando o total de cada item (preço unitário x quantidade) e usando a primeira imagem do produto quando disponível.
* Exibir os totais financeiros do pedido: subtotal (calculado no código da view/controller), taxa de entrega (Model.TaxaEntrega) e valor total (Model.ValorTotal).
* Disponibilizar uma ação para edição do status do pedido por meio de um link que abre um modal.
* No modal, enviar um formulário via POST para a ação Editar do AdminPedidoController, informando o id do pedido e o novo status selecionado.
* Utilizar um script JavaScript para, ao clicar em “Editar”, preencher o campo hidden com o id do pedido e ajustar o select para o status atual, facilitando a atualização do status.

### Infos
## Carrinho
### Cartao
### ConfirmPag
### Index
### Infos
### Pix
## Home
### Index
## Loja 
### Detalhes
### Filtro
### Index
## Produto
### Criar 
### Editar
### Index
## Usuario
### Login
### Perfil
### Cadastrar
### Senha
## Pedido
### Detalhes
### Index
## Shared
### _Layout