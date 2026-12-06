# Gas Emission Extension

Extension of the Gas Emissions map prototype: a Django site where users pick a country, click a state or province on its map and see that region's greenhouse gas emissions per year, plus an AI-generated answer about climate change in the region.

**Category:** Academic · Team project
**Status:** Prototype
**Stack:** Django 5.0 · Django REST Framework · SQLite · jsVectorMap · ApexCharts · Google Gemini API

## Features

- Country pages with interactive maps for the United States, Mexico, Canada, Spain, Italy and Russia
- Emission charts per region and year, with the data source cited on each page (EPA, Mexico's national GHG inventory, the Canadian, Spanish and Italian governments)
- REST endpoint `GET /api/emisiones/` serving the `Emisiones` model (gas, year, region, CO2e emission)
- `POST /get-answer/` sends a question about the selected region to the Gemini API and returns the answer
- Management command `insertaremisiones` to load the emission records into the database

## Getting started

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt djangorestframework requests
export SECRET_KEY=...       # any long random string
export GEMINI_API_KEY=...   # Google Gemini API key
python manage.py migrate
python manage.py insertaremisiones
python manage.py runserver
```

Open http://127.0.0.1:8000/. The map scripts fetch the API from `http://127.0.0.1:8000`, so run the server on that port. Required environment variables: `SECRET_KEY`, `GEMINI_API_KEY`.

## Credits

Team project. Original repository: [AlexisEscamilla/djangoProyect](https://github.com/AlexisEscamilla/djangoProyect). Builds on [GasEmissions](https://github.com/raymondragonn/GasEmissions).
