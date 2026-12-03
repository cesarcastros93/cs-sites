# Site CS Sites

## Publicar no GitHub Pages
1. Crie um repositório (ex.: cs-sites) e envie TODO o conteúdo desta pasta para a raiz.
2. Settings → Pages → Deploy from a branch → main / (root) → Save.
3. Em 1–2 minutos: https://SEU-USUARIO.github.io/cs-sites/

## Editar (bloco CONFIG no fim do index.html)
- WHATSAPP: seu número com DDI e DDD, ex.: "5531999999999"
- WHATSAPP_TXT: o número como aparece no rodapé
- WORKS: os trabalhos que aparecem na janela "Navegue no site".
  Para incluir o site da festa ou da Nerd Games: crie portfolio/festa/ com o index.html (e as imagens),
  e tire o // da linha correspondente.
- PLANS: nomes, preços e o que entra em cada plano.

Nos sites do portfólio, cole logo antes de </head> a linha abaixo para tirar a introdução quando eles rodarem dentro da janela:
<script>if(self!==top){try{sessionStorage.setItem("ct_intro","1")}catch(e){}}</script>
