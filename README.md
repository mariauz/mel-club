# Mel Club — catálogo virtual

Site estático responsivo para catálogo de moda feminina, moda íntima e perfumes, com sacola de compras e finalização via WhatsApp.

## Como visualizar
Abra `index.html` no navegador. Para desenvolvimento local, também pode usar a extensão Live Server do VS Code.

## Antes de publicar
1. Abra `app.js` e altere `STORE.whatsapp` para o número oficial, no formato internacional, somente números. Exemplo: `5512991234567`.
2. Altere `STORE.instagram` e `STORE.tiktok` para os perfis oficiais.
3. Substitua os produtos demonstrativos no array `products` por produtos reais, com nome, categoria, preço, descrição, tamanhos/opções e fotos autorizadas da loja.
4. A logo `mel-club-logo.jpg` fica diretamente na raiz, junto do `index.html` (não mova para uma pasta).
5. Para mostrar mais fotos e cores específicas em cada peça, adicione `gallery: ["foto-frente.jpg", "foto-costas.jpg"]` e `colors: ["Bege", "Preto"]` ao produto correspondente no `app.js`. As imagens devem estar em caminhos acessíveis pelo site.
6. Revise as condições comerciais (frete, parcelamento, disponibilidade e entregas) antes de divulgar.

## Publicar no GitHub Pages
Crie um repositório no GitHub, envie os arquivos desta pasta para a raiz do repositório e, em **Settings → Pages**, escolha **Deploy from a branch**, selecione `main` e `/ (root)`. Salve e aguarde a publicação.

## Observações
- O site não processa pagamentos nem confirma estoque: ele organiza o pedido e abre uma conversa no WhatsApp.
- O carrinho funciona no navegador durante a visita. O conteúdo é enviado em uma mensagem pronta ao WhatsApp.
- As imagens atuais são imagens ilustrativas externas e devem ser trocadas pelas fotos reais do catálogo antes do lançamento.
