# Mel Club — catálogo virtual

Site responsivo de catálogo para moda feminina, pijamas, lingerie e perfumes importados. O projeto usa HTML5, CSS3 e JavaScript puro (sem backend obrigatório), com menu por departamentos, filtros, trilhos horizontais de produtos, busca, carrinho persistido no navegador e finalização pelo WhatsApp.

## Estrutura
- `index.html`: página inicial e departamentos/catálogos.
- `styles.css`: identidade visual, layout responsivo e componentes.
- `app.js`: catálogo demonstrativo, filtros, busca, carrinho e mensagens do WhatsApp.
- `assets/mel-club-logo.jpg`: logo enviada para a Mel Club.

## Antes de publicar
1. Em `app.js`, substitua `STORE.whatsapp` pelo número oficial no formato internacional, somente números (ex.: `5512991234567`).
2. Substitua `STORE.instagram` e `STORE.tiktok` pelos perfis oficiais.
3. Troque os produtos demonstrativos (nome, categoria, preço, descrição, tamanhos e fotos) pelos produtos reais da loja.
4. Revise as condições de frete grátis, parcelamento, estoque e entrega antes de divulgar.
5. As fotos atuais são fotografias ilustrativas carregadas de URLs externas; troque-as pelas fotos autorizadas dos produtos para representar fielmente o estoque.

## Como visualizar
Abra `index.html` no navegador ou use a extensão Live Server do VS Code.

## Publicar no GitHub Pages
Envie todos os arquivos desta pasta para a raiz de um repositório GitHub. Em **Settings → Pages**, escolha **Deploy from a branch**, selecione `main` e `/ (root)`.

## Observações técnicas
- Não há necessidade de Java para este escopo: o catálogo é estático e o JavaScript atende às interações no navegador. Se futuramente precisar de login, painel administrativo, estoque compartilhado e banco de dados, podemos adicionar um backend (por exemplo, Java com Spring Boot ou Node.js).
- O site não processa pagamentos nem confirma estoque. Ele organiza o pedido e abre o WhatsApp com os detalhes.
- O carrinho fica salvo no navegador do cliente usando `localStorage`.
