# FALHAS — o que quebrou (mais recente no topo)

| data | o que quebrou | menor correção | causa |
|---|---|---|---|
| 22/12/2026 | a tradução trocou nomes de peças (Zelador, playbook, nome do projeto) e deixou os links das peças na versão em português | conferir nomes e trocar `/guia/` por `/guia/en/` e `/guia/es/` antes do revisor | prompt |
| 22/12/2026 | o endereço impresso nos banners (`inematds.github.io/exb-pub`) dava 404 | `index.html` na raiz que leva ao guia, no idioma do navegador | infra |
| 22/12/2026 | o texto-fonte (`corpo.pt.html`) estava mais velho que a página no ar; montar por ele apagaria seções | refazer o texto-fonte a partir da página antes de montar | infra |
| 22/12/2026 | o guia mostrava a estrutura pelo caminho de um reel e parecia uma fábrica de vídeos | exemplo trocado por um projeto real; vídeo só divulga | prompt |
