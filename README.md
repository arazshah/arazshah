![Araz Shahkarami, Geospatial AI and Python Engineering](assets/portfolio-hero.svg)

[**Website**](https://araz.me/) · [**Résumé**](https://cv.araz.me/) · [**LinkedIn**](https://www.linkedin.com/in/araz-shahkarami/) · [**فارسی**](README.fa.md)

I build spatial software in Python: an open-source analysis engine, reproducible research workflows, and a hosted PostGIS product. I care about making the steps between a question and a map visible.

## Selected work

### 01 / S3Geo: open-source spatial analysis engine

A map is more useful when you can see how it was made. S3Geo runs spatial tools through a validated plan and returns the result with an execution trace. The Vienna accessibility demo uses a rule-based plan and requires no model key. Python users can start with the engine; QGIS users can try the experimental plugin.

![S3Geo workflow: ask a spatial question, run a validated plan, inspect the map and execution trace](assets/s3geo-workflow.svg)

[**Explore the engine ↗**](https://github.com/arazshah/smart_spatial_system) · [Run the Vienna demo](https://github.com/arazshah/smart-spatial-vienna-accessibility) · [Try the QGIS plugin](https://github.com/arazshah/smart_spatial_system/releases/tag/qgis-plugin-v0.2.0)

### 02 / Lake Urmia: reproducible satellite analysis

A Sentinel-2 case study comparing **open water and salt crust** across two late-summer observations, **2018 and 2025**, on a common **20 m grid**. The project reports agreement on **197 numerical cross-checks** against an independent implementation. That measures computational agreement, not classification accuracy. Live language-model evaluation is still pending.

[![Sentinel-2 classification maps comparing Lake Urmia in 2018 and 2025](https://raw.githubusercontent.com/arazshah/smart-spatial-urmia-lake-shrinkage/48c212d59bcc110f77627a5b02d60719b94f1d10/paper/figures/fig2_class_maps.png)](https://github.com/arazshah/smart-spatial-urmia-lake-shrinkage/blob/48c212d59bcc110f77627a5b02d60719b94f1d10/paper/figures/fig2_class_maps.png)

*Figure: classification outputs from the Lake Urmia study, not illustrative artwork.*

[**Read the case study ↗**](https://github.com/arazshah/smart-spatial-urmia-lake-shrinkage/tree/48c212d59bcc110f77627a5b02d60719b94f1d10) · [Open the repository](https://github.com/arazshah/smart-spatial-urmia-lake-shrinkage)

### 03 / PostGIS.ir: a hosted database and WebGIS workspace

Create a PostGIS database, import a spatial layer, and turn it into a map. The hosted workspace brings database setup, mapping, and QGIS connectivity into one workflow, with Persian documentation.

[**Visit PostGIS.ir ↗**](https://postgis.ir/) · [Source repository](https://github.com/arazshah/postgis) · [User guide](https://postgis.ir/help/)

## More ways to explore

- **Architecture:** [GeoChat Platform](https://github.com/arazshah/geochat-platform) is the plugin SDK and execution kernel; [S3Geo Web](https://github.com/arazshah/s3geo) is a separate web workbench around the engine.
- **Open source:** I contributed Persian GIS terminology and interface translations to [GeoLibre, PR #1758](https://github.com/opengeos/GeoLibre/pull/1758).
- **Research and teaching:** [Cairo vegetation change](https://github.com/arazshah/smart-spatial-cairo-vegetation-change) · [Conference and teaching slides](https://slides.araz.me/) · [GIS notes](https://github.com/arazshah/gis-notes) · [Data Science with Python (Persian)](https://github.com/arazshah/Data-science-with-python)
- **Other products:** [Mapathon](https://github.com/arazshah/mapathon-ai), a Persian map assistant · [Vaqt.me](https://vaqt.me/), a digital business card and appointment-request link.

**Open to collaboration** on open-source GIS, applied GeoAI research, and technical talks. [Get in touch](mailto:mail@araz.me).
