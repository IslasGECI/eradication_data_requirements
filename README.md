<a href="https://www.islas.org.mx/"><img src="https://www.islas.org.mx/img/logo.svg" align="right" width="256" /></a>

# Eradication Data Requirements
Tools for planning and tracking wildlife eradication projects on islands.

## What it does
This project helps teams turn field records into clear summaries and charts for eradication work. It can produce progress summaries, population estimates, and visual reports from uploaded data.

## Usage
Run the service and send your data to it to receive results (summaries or charts). See `DOCS.md` for the available service requests.

## Before you start
- Have your project data files ready (CSV files, and a JSON settings file when a chart needs custom settings).
- Choose how you want to run the project: Docker (recommended) or a local Python setup.

## Run the project
### Docker (preferred)
1. Build the image:
   ```bash
   docker build -t eradication-data-requirements .
   ```
2. Start the service:
   ```bash
   docker compose up external_erd_api
   ```
3. The service will be available at `http://localhost:1001`.

### Local Python setup
1. Install Python 3.9 or newer.
2. Install the project:
   ```bash
   make install
   ```
3. Start the service:
   ```bash
   uvicorn eradication_data_requirements.api:api --host 0.0.0.0 --port 10000
   ```
