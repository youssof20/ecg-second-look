# ECG Second Look

ECG image digitization and interpretation-training prototype.

The training mode works offline after installation. Image analysis runs through a local Python service.

Not a medical device.

## Features

* ECG interpretation training
* page and lead detection from ECG images
* trace extraction and basic measurements
* signal quality checks
* experimental pattern flags
* synthetic test fixtures

## Run

App:

```bash
cd app
npm.cmd install
npm.cmd run dev
```

API:

```bash
python -m venv .venv
.\.venv\Scripts\pip.exe install -r api\requirements.txt
.\.venv\Scripts\python.exe -m uvicorn ecg_api.main:app --app-dir api --reload --port 8000
```

## Test

```bash
cd app
npm.cmd run test
npm.cmd run lint
npm.cmd run typecheck
npm.cmd run build
```

From the repository root:

```bash
.\.venv\Scripts\python.exe -m pytest api\tests -q
.\.venv\Scripts\python.exe scripts\benchmark_pipeline.py
```

## Limits

The image-analysis pipeline has not been clinically validated.

Pattern flags are experimental and should not be used for patient-care decisions.

## Docs

Additional notes are in `docs/`.

## License

MIT
