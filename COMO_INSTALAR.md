# Garagem OS — instalar no iPhone

Este app não passa pela App Store — ele instala como um **PWA** (web app), que no
iOS funciona igual a um app nativo: ícone na tela de início, tela cheia sem
barra do Safari, e os dados ficam salvos só no seu aparelho.

## 1. Hospede os arquivos (precisa de uma URL, não funciona abrindo local)

Escolha uma opção gratuita, sem precisar saber programar:

**Netlify Drop (mais rápido)**
1. Acesse https://app.netlify.com/drop
2. Arraste a pasta `garagem-pwa` inteira (com os 5 arquivos) pra lá
3. Você recebe uma URL tipo `https://algum-nome.netlify.app`

**GitHub Pages** (se você já usa GitHub)
1. Crie um repositório novo
2. Suba os 5 arquivos na raiz
3. Ative GitHub Pages em Settings → Pages

## 2. Instale no iPhone

1. Abra a URL da hospedagem **no Safari** (tem que ser Safari, não Chrome)
2. Toque no ícone de compartilhar (o quadrado com seta pra cima)
3. Toque em **"Adicionar à Tela de Início"**
4. Confirme o nome "Garagem OS" e toque em **Adicionar**

Pronto — vai aparecer um ícone na tela de início. Ao abrir por ele, roda em
tela cheia, sem barra de endereço, como um app instalado.

## Sobre os dados

Tudo fica salvo localmente no navegador daquele iPhone (não sincroniza entre
aparelhos, não vai pra nenhum servidor). Se desinstalar o app ou limpar os
dados do Safari, as ordens se perdem — vale exportar/anotar informações
importantes.

## Se quiser ir além (app 100% nativo na App Store)

Isso exigiria reescrever em Swift/SwiftUI (ou React Native), ter um Mac com
Xcode e uma conta paga de desenvolvedor Apple (US$ 99/ano) pra publicar. Se
topar seguir esse caminho, dá pra usar este mesmo app como referência de
funcionalidade e layout.
