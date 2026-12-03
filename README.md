# Dustbin Monitoring System

A  dashboard that displays the latest fill percentages for dustbins 32, 35, and 36. It reads sensor records from Firebase Realtime Database and refreshes the dashboard every five seconds.

## Requirements

- Python 3 and pip
- A Firebase service account with access to the configured Realtime Database
- Sensor data in the database (the sensor hardware and data-upload code are not included in this project)

## Setup and run

From the project directory, create a virtual environment and install the dependencies:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Set `FIREBASE_CREDENTIALS` to the **contents** of your Firebase service account JSON file, not its file path. For example, in PowerShell:

```powershell
$env:FIREBASE_CREDENTIALS = Get-Content -Raw -LiteralPath 'C:\path\to\service-account.json'
python app.py
```

Open http://localhost:5000. The `PORT` environment variable can override the default port. Keep the service account file and its contents private; do not commit them to the repository.

The database URL is currently hard-coded in `app.py`. Change it there if you use a different Firebase project, and ensure the service account can read its Realtime Database.

## Data and API

The application reads records under `data/<dustbin_id>/<timestamp_key>`. For each of the three configured IDs, it selects the lexicographically greatest key, so keys must sort in chronological order. Each record can contain `dustbin_no` and a numeric `percentage`:

```json
{
  "data": {
    "32": {
      "2025-01-01T12:00:00Z": { "dustbin_no": "32", "percentage": 75 }
    }
  }
}
```

- `GET /` serves the dashboard.
- `GET /get-data` returns the latest available values as JSON, keyed by dustbin ID. Missing bins are omitted; nonnumeric percentages become `"No data"`, and numeric values outside 0–100 become 100. An empty `data` node returns HTTP 404.

## Project structure

- `app.py` — Flask routes and Firebase connection
- `templates/index.html` — dashboard and polling code
- `static/` — dashboard images
- `requirements.txt` — Python dependencies
- `procfile` — deployment command (currently refers to `server:app`; the application module in this project is `app:app`)

The direct `python app.py` command enables Flask debug mode and is intended for local development. For a Gunicorn deployment on a supported platform, use `gunicorn app:app` and configure `FIREBASE_CREDENTIALS` in the hosting environment.
