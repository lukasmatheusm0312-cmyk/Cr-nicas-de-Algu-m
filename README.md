# Crônicas das Terras Esquecidas — PWA

Projeto inicial funcional de RPG single-player 2D, feito com HTML, CSS e JavaScript puro.

## Testar no celular
1. Extraia o ZIP usando o gerenciador de arquivos do Android.
2. Para testar localmente, use um editor/servidor local que sirva os arquivos por HTTP. Abrir `index.html` diretamente (`file://`) permite testar a interface, mas não ativa a instalação PWA nem o modo offline.
3. Para instalar como aplicativo, publique os arquivos em um endereço HTTPS.

## Publicar gratuitamente pelo celular usando GitHub Pages
1. Crie uma conta em https://github.com/ e entre no navegador.
2. Crie um repositório público chamado `cronicas-terras-esquecidas`.
3. Toque em **Add file → Upload files** e envie o conteúdo desta pasta (index.html, styles.css, app.js, manifest.webmanifest, sw.js, README.md e a pasta icons).
4. Abra **Settings → Pages**.
5. Em **Build and deployment**, selecione **Deploy from a branch**, escolha `main` e `/ (root)`, depois **Save**.
6. Aguarde a publicação. O endereço será parecido com `https://SEU-USUARIO.github.io/cronicas-terras-esquecidas/`.
7. Abra o endereço no Chrome ou Opera compatível, aguarde carregar e use o menu do navegador → **Instalar app** ou **Adicionar à tela inicial**.

## Como jogar
- Comece uma campanha e escolha nome e classe.
- Explore regiões. Algumas exigem nível mínimo.
- Em combate, escolha Atacar, Habilidade, Poção ou Defender.
- A experiência aumenta seu nível e melhora seus atributos.
- O jogo salva automaticamente no armazenamento local do navegador. Use o mesmo navegador e não limpe os dados do site para preservar o progresso.

## Observações
- A versão inicial inclui quatro classes, cinco regiões e encontros por turnos.
- O salvamento é local neste dispositivo/navegador; não existe conta ou sincronização em nuvem.
- A imagem de capa carrega de uma fonte externa; o jogo mantém interface e mecânicas principais disponíveis sem ela.
- Este é um protótipo inicial extensível: mapas com movimentação livre, mais missões, diálogos, loja e arte própria podem ser adicionados nas próximas versões.
