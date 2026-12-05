# Biblical Atlas — Acervo histórico e geográfico bíblico

Repositório público de dados históricos, geográficos e narrativos para estudo da Bíblia, independente de qualquer aplicação de visualização. O escopo compreende toda a narrativa bíblica, não apenas Atos.

## Responsabilidade

Este repositório é a fonte canônica do acervo: lugares, acontecimentos, referências bíblicas, cronologias, personagens e grupos, percursos terrestres e marítimos, relações entre eventos, fontes e graus de incerteza. Os dados são versionados em formatos abertos (GeoJSON e JSON). Não contém o web-app nem depende de banco de dados ou serviço de aplicação.

## Organização

- `data/<coleção>/events.geojson`: acontecimentos geolocalizados.
- `data/<coleção>/places.geojson`: localidades (estrutura prevista).
- `data/<coleção>/routes.geojson`: percursos documentados ou reconstruídos (previsto).
- `data/<coleção>/people.json` e `narratives.json`: personagens, grupos e linhas narrativas (previstos).
- `schemas/`: contratos e validação.
- `docs/`: critérios editoriais, históricos e geográficos.

A primeira coleção, `data/acts/`, cobre os 28 capítulos de Atos. Outras coleções poderão representar patriarcas, Êxodo, monarquias, profetas, ministério de Jesus e demais períodos bíblicos. Nenhuma coleção é pressuposto estrutural do modelo.

A Escritura é a fonte primária do relato. Datas estimadas, identificações tradicionais e trajetos hipotéticos devem ser explicitamente distinguidos da informação textual. Consulte [critérios editoriais](docs/editorial.md) na branch development.

## Visualização

- **Lumina Maps**: https://github.com/EDortta/lumina-maps — aplicação web independente (Svelte, Go, SQLite), responsável pela navegação histórica, temporal e geográfica.
- **uMap**: https://umap.openstreetmap.fr/en/map/atlas-historico-do-livro-de-atos_1494244 — visualização alternativa da coleção Atos.

A branch `development` contém os dados em elaboração. O aplicativo consumirá versões identificáveis do acervo; SQLite será uma projeção local reconstruível, não a fonte canônica. 
