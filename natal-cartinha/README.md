# Cartinha de Natal

Página estática para celular: envelope com play, cortinas e vídeo. Não precisa de build.

## Publicar

1. Crie um repositório **privado** no GitHub e envie estes arquivos para a raiz.
2. Na Vercel: Add New > Project > importe o repositório.
3. Framework Preset: **Other**. Deixe Build Command e Output Directory vazios. Deploy.
4. No `index.html`, troque `/capa.jpg` em `og:image` pelo endereço completo do site, para a imagem aparecer no WhatsApp.

## Trocar conteúdo

- Vídeo: substitua `natal.mp4`, com o mesmo nome (vertical, 1080x1920).
- Textos: `index.html`.
- Fotos do envelope: `foto1.jpg`, `foto2.jpg` e `foto3.jpg`.
