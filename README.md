# Prepare-se

Página estática para assistir e pesquisar os 66 vídeos da coleção no Internet Archive.

## Como usar

Abra `index.html` no navegador com conexão à internet. A página carrega a lista de arquivos pela API pública do Internet Archive e reproduz os vídeos diretamente de lá; não hospeda nem baixa cópias.

`index2.html` é uma cópia da página principal que também exibe os vídeos extras cadastrados em `videos.json`. A página principal (`index.html`) não usa esse arquivo e permanece independente.

Para cadastrar um vídeo extra, edite `videos.json` e acrescente um objeto com nome, descrição e URL direta para o arquivo de vídeo:

```json
[
  {
    "name": "Nome do vídeo",
    "description": "Descrição do vídeo",
    "url": "https://exemplo.com/video.mp4"
  }
]
```

Separe vários objetos por vírgula e mantenha o JSON válido. A URL deve apontar para um vídeo reproduzível pelo navegador, como MP4 ou WebM. Para que `index2.html` consiga ler `videos.json`, sirva os arquivos pelo mesmo site/servidor; abrir `index2.html` diretamente como `file://` não permite ao navegador buscar o JSON local.