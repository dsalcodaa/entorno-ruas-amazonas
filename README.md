# Como é a rua: entorno dos domicílios no Amazonas

Mapa dos 10 itens que o IBGE observou nas ruas no Censo 2022: calçada, obstáculo, rampa, árvores, iluminação, pavimento, bueiro, ponto de ônibus, sinalização para bicicleta e circulação. Cobre os 62 municípios do Amazonas. Dá para escolher bairro, setor censitário ou rua.

**Abrir:** https://dsalcodaa.github.io/entorno-ruas-amazonas/

## Situação dos dados (22/12/2026)

- Município, bairro e setor: valores do IBGE.
- Rua: conta os trechos (faces de quadra) da rua, com o dado de cada trecho baixado do serviço WFS do IBGE (129.167 trechos no Amazonas). Cerca de 3% dos trechos de Manaus, e até 38% em alguns municípios do interior, ficam fora do levantamento do IBGE e aparecem em cinza.
- Trechos com o mesmo nome a mais de 200 m entre si contam como ruas diferentes. Uma avenida com falhas no traçado do IBGE pode aparecer dividida.

## Arquivos

- `index.html`: a página (MapLibre GL, sem etapa de build).
- `dados/<código do município>.json`: setores, bairros, ruas e trechos. Coordenadas em graus × 100.000, cada ponto como diferença do anterior.

Para abrir no computador: `python -m http.server` nesta pasta. Não funciona com duplo clique no arquivo.

## Fontes

IBGE, Censo Demográfico 2022: agregados por setor das características urbanísticas do entorno, malha de setores e base de faces de logradouros. Mapa de fundo: © OpenStreetMap. Elaboração: NEX, Núcleo de Estudos Estratégicos.
