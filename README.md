# Sollo Madeiras — versão de apresentação (GitHub Pages)

Esta versão é estática (HTML, CSS e JavaScript) e pode ser publicada gratuitamente no GitHub Pages.

## O que funciona nesta demonstração
- Página inicial responsiva.
- Catálogo com busca e filtros por categoria.
- Página de detalhes de produto.
- Formulário de reserva em modo demonstrativo.

## Limitação importante
O formulário **não envia nem salva** reservas. O GitHub Pages não executa PHP nem MySQL. Os produtos são exemplos ilustrativos em `assets/products.js`, não representam confirmação do estoque da loja.

## Publicar no GitHub Pages
1. Crie um repositório público chamado `sollo-madeiras` em https://github.com/new
2. Extraia o ZIP e envie todos os arquivos e pastas para a raiz do repositório (o `index.html` deve ficar na raiz).
3. No repositório, entre em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Aguarde a publicação. O endereço será `https://SEU-USUARIO.github.io/sollo-madeiras/`.

## Personalizar antes da apresentação
- Edite os produtos e imagens em `assets/products.js`.
- Troque as imagens genéricas por fotografias autorizadas da Sollo.
- Substitua o símbolo provisório "S" pela logo oficial.
- Confira telefone e endereço em `index.html` e no rodapé das outras páginas.

## Próxima etapa para produção
A versão PHP + MySQL do projeto deve ser publicada em hospedagem que suporte PHP e banco de dados. Lá poderemos ativar reservas reais e painel administrativo. Não use este formulário demonstrativo para receber pedidos reais.
