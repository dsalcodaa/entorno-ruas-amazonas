# Como é a rua: entorno dos domicílios no Amazonas

Mapa dos 10 itens que o IBGE observou nas ruas no Censo 2022: calçada, obstáculo, rampa, árvores, iluminação, pavimento, bueiro, ponto de ônibus, sinalização para bicicleta e circulação. Cobre os 62 municípios do Amazonas. Dá para escolher bairro, setor censitário ou rua.

**Abrir:** https://dsalcodaa.github.io/entorno-ruas-amazonas/

## Situação dos dados (17/12/2026)

- Município, bairro e setor: valores do IBGE.
- Rua: por enquanto, a soma dos setores por onde ela passa. O IBGE publicou o dado por trecho em 16/12/2026, mas o servidor não respondeu no dia 17. A página já está preparada para recebê-lo.
- Trechos com o mesmo nome a mais de 200 m entre si contam como ruas diferentes. Uma avenida com falhas no traçado do IBGE pode aparecer dividida.

## Arquivos

- `index.html`: a página (MapLibre GL, sem etapa de build).
- `dados/<código do município>.json`: setores, bairros, ruas e trechos. Coordenadas em graus × 100.000, cada ponto como diferença do anterior.

Para abrir no computador: `python -m http.server` nesta pasta. Não funciona com duplo clique no arquivo.

## Fontes

IBGE, Censo Demográfico 2022: agregados por setor das características urbanísticas do entorno, malha de setores e base de faces de logradouros. Mapa de fundo: © OpenStreetMap. Elaboração: NEX, Núcleo de Estudos Estratégicos.
