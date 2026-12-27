# Provenance

World Bank Indicators API v2, source 2 (World Development Indicators), retrieved 27 December 2026 with User-Agent `DataHub (+https://datahub.io)`. Responses are kept unchanged, gzipped:

- `ER.H2O.FWTL.K3.json.gz`: https://api.worldbank.org/v2/country/all/indicator/ER.H2O.FWTL.K3?format=json&per_page=30000&source=2
- `ER.H2O.FWTL.K3.metadata.json.gz`: https://api.worldbank.org/v2/sources/2/series/ER.H2O.FWTL.K3/metadata?format=json
- `ER.H2O.FWAG.ZS.json.gz`: https://api.worldbank.org/v2/country/all/indicator/ER.H2O.FWAG.ZS?format=json&per_page=30000&source=2
- `ER.H2O.FWAG.ZS.metadata.json.gz`: https://api.worldbank.org/v2/sources/2/series/ER.H2O.FWAG.ZS/metadata?format=json
- `ER.H2O.FWST.ZS.json.gz`: https://api.worldbank.org/v2/country/all/indicator/ER.H2O.FWST.ZS?format=json&per_page=30000&source=2
- `ER.H2O.FWST.ZS.metadata.json.gz`: https://api.worldbank.org/v2/sources/2/series/ER.H2O.FWST.ZS/metadata?format=json
- `countries.json.gz`: https://api.worldbank.org/v2/country/all?format=json&per_page=500 (tells countries from groups)

Licence: each series' own metadata says "License_Type: CC BY-4.0" and "License_URL: https://datacatalog.worldbank.org/public-licenses#cc-by". `scripts/build.py` stops if that changes.

Original producers, from the metadata: Food and Agriculture Organization of the United Nations, AQUASTAT.

Changes made: three series put side by side in one row per place and year; withdrawals rounded to four decimals, percentages to two; a column added giving the first year of each run of identical withdrawal figures; countries and groups in separate files; years with no figure left out. The monthly job replaces these files when the data changes.
