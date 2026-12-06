# Hidrografia, relevo e províncias

## Dados físicos
- Natural Earth v5.1.2: https://github.com/nvkelso/natural-earth-vector/tree/v5.1.2/geojson
- Marine and lake names at 1:50m; named river centerlines at 1:10m, simplified and selected for the region around Acts. Labels are geographic reference names, not necessarily ancient hydronyms.
- Relief: Natural Earth Shaded Relief 1:50m v3.2.0: https://www.naturalearthdata.com/downloads/50m-raster-data/50m-shaded-relief/ — cropped to [-15,15,65,58], resampled to Web Mercator, transparent water tone and shadow-only PNG. Two numbered base64 parts are concatenated by the app. Modern terrain reference, not a reconstruction of ancient terrain and not suitable for precise elevation measurement.
- Natural Earth public domain: https://www.naturalearthdata.com/about/terms-of-use/

## Provincial context
- Initial representative names at 30, 41, 44 and 46 CE, not exhaustive, using latest snapshot at or before selected year. Anchors are schematic, not provincial centroids.
- Chronology reference: https://www.biblegateway.com/resources/encyclopedia-of-the-bible/Province ; timing of reorganizations is deliberately conservative.
- Candidate actual boundary sources, pending confirmation of provenance and redistribution license:
  - https://projectmercury.eu/datasets/ (AWMC boundaries 14 and 69 CE)
  - https://services1.arcgis.com/apXLh7dI0ZzfRO8S/ArcGIS/rest/services/Cultural_Shapefiles_Apr_2024/FeatureServer (layers 11 and 13; line geometries; license metadata absent).
  - https://commons.wikimedia.org/wiki/File:Roman_Empire_in_54_AD.png (public domain map, not georeferenced).
- Do not apply 117/200 CE provinces backwards. Boundary feature contract: kind=province-boundary, snapshot_year matching a label snapshot, line geometry, source and precision. No boundary geometries published yet.
