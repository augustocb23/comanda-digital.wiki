# Exercícios de Teste

[Formulário para feedback](https://docs.google.com/forms/d/e/1FAIpQLSfX6oxtYsLDSXmmc6shyv6aSq6pll5haMVzX2SAcAw-HXNeFA/viewform)

## Login e cadastro de funcionários

1. Faça login no sistema ([clique aqui](http://comandadigital.ddns.net/login)) utilizando o usuário `admin` e senha `admin`
2. Cadastre um novo funcionário
3. Faça logout e utilize o novo usuário recém cadastrado

## Cadastro de produtos

1. Acessa a página [Produtos](http://comandadigital.ddns.net/produtos)
2. Cadastre um produto informando o estoque
3. Cadastre outro produto com estoque nulo

## Cadastro de comandas

1. Em outra aba, acesse a [página principal](http://comandadigital.ddns.net)
2. Crie uma nova comanda informando nome e mesa
3. Crie mais duas comandas para outra mesa
4. Selecione a primeira mesa - a única comanda deverá ser carregada automaticamente
5. Selecione a segunda mesa - o botão `Comandas` deverá piscar, indicando que deve selecionar a comanda
6. Crie uma terceira comanda nessa mesma mesa através do menu `Comandas`
7. Utilize o botão `Editar` para alterar nome e mesa da comanda atual

## Cadastro de pedidos

1. Com uma comanda selecionada, pesquise pelo produto, informe a quantidade e clique no botão `Adicionar`
2. Volte na página [Produtos](http://comandadigital.ddns.net/produtos) e clique em `Atualizar`. O estoque deverá ser atualizado, se tiver.
3. Cancele o pedido selecionando a situação `Cancelado`. O produto deverá ser devolvido ao estoque.
4. Adicione outros pedidos à comanda

## Finalizar comanda

1. Com uma comanda selecionada, clique em `Finalizar`
2. Informe a situação da comanda
3. Faça o mesmo para finalizar as outras comandas

# Opções não concluídas

Devem ser atualizadas ao longo da semana e podem não estar disponíveis (página de erro `HTTP 404`)

- [ ] Página de erro personalizada
- [ ] Grupos de usuários e permissões (página funcionários)
- [ ] Botão `Ver todas` (página principal)
- [ ] Acesso para clientes (link na página de login)