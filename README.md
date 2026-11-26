# Dupi Joias — Catálogo de joias em prata e opala

Site estático (uma página) para a **Dupi Joias** — joias em prata com opala de Pedro II (PI).
Catálogo filtrável, visualização rápida, sacola persistente e pedido direto pelo WhatsApp.

## Sobre a loja
- **Nome:** Dupi Joias
- **Instagram:** [@dupijoias](https://www.instagram.com/dupijoias)
- **WhatsApp:** +55 86 99530-7095
- **Bio:** “A magia da Opala de Pedro II · Jóias que contam histórias · DU PI para todo o Brasil”

## Funcionalidades
- Hero com pedra de opala interativa (responde ao movimento do mouse/dedo)
- Catálogo com filtros por categoria (Todas, Anéis, Colares, Brincos, Pulseiras, Conjuntos)
- Visualização rápida de cada peça (modal)
- Sacola com persistência em `localStorage`
- Pedido enviado pelo WhatsApp com mensagem formatada (itens + subtotal)
- Seção “Sobre a opala” com dicas de conservação
- Atendimento com link direto para o WhatsApp
- Layout responsivo e respeito a `prefers-reduced-motion`

## Estrutura
```
index.html                          página única (hero, catálogo, sobre, atendimento)
Dupi Joias _ Joias em prata e opala.html   versão original salva
README.md
```
Todo o CSS e JS estão embutidos no `index.html` (sem dependências externas, sem build).

## Como abrir
Duplo clique em `index.html`, ou sirva localmente:

```bash
python3 -m http.server 8000
# acesse http://localhost:8000
```

## Personalização
- **Número do WhatsApp:** constante `WA` no `<script>` do `index.html`
- **Produtos:** array `P` no `<script>` (nome, categoria, preço, preço antigo, badge, descrição, pedras, imagem)
- **Cores:** variáveis CSS em `:root` (`--o1..--o4` são os tons de opala)
- **Imagens:** URLs do Pexels nos produtos (podem ser trocadas por fotos próprias)

## Créditos
- Imagens de joias: [Pexels](https://www.pexels.com/) (licença gratuita)
- Fontes: [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) e [Newsreader](https://fonts.google.com/specimen/Newsreader) (Google Fonts)

## Licença
Uso livre para a Dupi Joias.
