# Integração uMap

Mapa: https://umap.openstreetmap.fr/en/map/atlas-historico-do-livro-de-atos_1494244

URL remota GeoJSON:

https://raw.githubusercontent.com/EDortta/biblical-atlas/development/data/acts/events.geojson

No modo de edição do mapa, crie uma camada chamada Atos — Jerusalém e primeiros acontecimentos. Nas propriedades da camada, procure Dados remotos (Remote data), informe a URL acima e selecione GeoJSON. Ative carregamento dinâmico se necessário. Configure o título do popup com {name} e conteúdo com {description}. Use agrupamento de marcadores (cluster) ou a lista de dados para eventos sobrepostos; não altere as coordenadas. Salve e valide em sessão anônima. O cache do GitHub/uMap pode atrasar atualizações. Não importar como cópia estática se desejar sincronização. A branch development é a fonte piloto; eventual migração para main exige alteração da URL.

Documentação: https://discover.umap-project.org/support/advanced/
