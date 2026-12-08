# Prepare-se

Página estática para assistir e pesquisar os 66 vídeos da coleção "Verdade Oculta — Prepare-se", hospedada no Internet Archive.

Publicada pelo GitHub Pages em https://prepare-se.vvitordantas.com.br.

## Como funciona

A página carrega a lista de arquivos pela API pública do Internet Archive e reproduz os vídeos diretamente de lá; não hospeda nem baixa cópias. Tem busca por título, botões de anterior/próximo e reprodução automática do vídeo seguinte.

Também é um PWA: pode ser instalada no celular ou no computador. O Service Worker (`sw.js`) guarda em cache a página, o manifesto e os ícones, para que a interface abra mesmo sem conexão. Os vídeos sempre exigem internet.

## Arquivos

- `index.html` — a página inteira (HTML, CSS e JavaScript, sem dependências nem build).
- `manifest.webmanifest` — configuração do app instalável.
- `sw.js` — Service Worker com o cache da interface.
- `icons/` — ícones do app.
- `CNAME` — domínio próprio do GitHub Pages.

## Como rodar localmente

Abra `index.html` no navegador com conexão à internet. Para testar o Service Worker e a instalação como app, sirva a pasta por HTTP, por exemplo:

```bash
python3 -m http.server 8000
```

e acesse http://localhost:8000.

## Atualizações

Ao alterar arquivos guardados em cache, aumente a versão de `CACHE_NAME` em `sw.js` para que os navegadores descartem o cache antigo.

## Licença

MIT — veja `LICENSE`.
