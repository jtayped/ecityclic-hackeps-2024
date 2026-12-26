# Ecityclic

A recommender for city council paperwork, built at HackEPS 2024, my first hackathon. You pick the procedures ("tràmits") a citizen has done, and an LSTM trained on past sessions predicts which one they'll need next.

![The app with one procedure selected and a recommendation below it](screenshot.png)

## Run it

With Docker:

```sh
docker compose up --build
```

Open http://localhost:3000, search for a procedure and click "Afegir". The recommendation shows up at the bottom of the right-hand panel and changes as you add, remove or reorder procedures. The trained model is in the repo, so you don't need to train anything first.

You can also ask the model directly:

```sh
curl localhost:3000/api/predict -H 'Content-Type: application/json' \
  -d '{"sequence": ["fiYfkvA4rz/ML+AOCJ4FcFcF600sMiHFaHqvKV0hZuU="]}'
```

### Without Docker

You need Python 3.12 and Node 22. Start the API on port 5000:

```sh
cd backend
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python app.py
```

Then the web app on port 3000, in another terminal:

```sh
cd frontend
npm ci
npm run dev
```

## How it works

| Folder | What it is |
|--------|------------|
| [`training/`](training) | PyTorch notebook that turns session logs into sequences and trains the model |
| [`backend/`](backend) | Flask API that searches procedures and runs the model |
| [`frontend/`](frontend) | Next.js app that forwards `/api/*` to the backend |

1. The notebook groups the logs by session and learns to predict the next procedure from the previous three. It writes `output/model.pth` and `output/mapping.json`, which gives each procedure ID its index in the model.
2. The backend has copies of both in `backend/model/`, as `tramit_model_big.pth` and `tramit_mapping.json`. It takes the last three procedures you selected, runs the model, and returns the most likely one you haven't already picked.
3. The frontend asks for a new prediction every time the selection changes.

## Data

`backend/data/tramits.csv` is the hackathon's list of 502 procedures, with ID, title and whether each is still active.

The session logs, `accions.csv`, are not in this repo, so the notebook can't be re-run without them. Its saved outputs are still there to read. If you have the logs, put them in `training/data/` next to a copy of `tramits.csv`.
