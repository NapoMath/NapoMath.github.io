# Como publicar

1. Crie uma conta em github.com.
2. Crie um repositório **público** chamado `seuusuario.github.io`.
3. Envie o **conteúdo** desta pasta ("Add file" → "Upload files"), mantendo as subpastas
   que começam com `_` (`_config.yml`, `_layouts`, `_posts`, ...).
4. Em *Settings → Pages*, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`.
5. Aguarde alguns minutos e abra `https://seuusuario.github.io`.

# Como escrever um artigo

Crie um arquivo em `_posts/` chamado `AAAA-MM-DD-titulo-sem-acentos.md`:

    ---
    layout: post
    lang: pt          # ou es
    title: "Título do artigo"
    ---
    Texto em Markdown. Fórmula no texto: $$x^2+1$$.

    $$
    \int_0^1 x\,dx = \tfrac12
    $$

Use `$$` para as fórmulas. Um artigo com data futura só aparece em uma nova publicação após essa data.

# O que ajustar

- `_config.yml`: nome, descrição, endereço do TikTok.
- `sobre.md`, `pesquisa.md`, `notas.md` e as versões em `es/`.
