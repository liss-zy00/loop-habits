# Hábitos (loop-habits)

App de hábitos em uma página só (PWA): instala no celular, funciona offline e guarda tudo no próprio aparelho
(`localStorage`). Sem servidor e sem conta.

## Rodar

Abra `index.html` no navegador, ou sirva a pasta (`python -m http.server`) para testar o modo offline (`sw.js`).

## Publicar

Cloudflare Pages, projeto **habitos-app** (https://habitos-app.pages.dev), ramo de produção `main`. Os dados do
celular ficam presos a esse endereço: publicar sempre nele, nunca em projeto novo. Subir só os arquivos do app
(copiar `index.html`, `sw.js`, `manifest.webmanifest`, `icon-*.png` para uma pasta limpa) e:

`npx wrangler pages deploy <pasta> --project-name habitos-app --branch main`

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | App inteiro (HTML, CSS e JS) |
| `sw.js` | Service worker (offline) |
| `manifest.webmanifest`, `icon-*.png` | Instalação como app |
| `make_icons.py` | Gera os ícones |
