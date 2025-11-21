# Breast Cancer Prediction

FastAPI serves the prediction API and a Vite/React dashboard provides the user interface. The Streamlit notebook-style app has been removed so the repo now focuses on the backend and frontend only.

## Project layout
- backend/ - FastAPI service that loads a scikit-learn pipeline (default `backend/breast_cancer_model.pkl`) and exposes the REST API.
- frontend/ - Vite + React single-page app that calls the API for predictions and shows feature-level reasoning.

## Backend
**Requirements:** Python 3.10+ (tested with 3.12).

**Setup:**
```bash
python -m venv .venv
.venv\\Scripts\\activate
pip install -r backend/requirements.txt
```
Place your trained pipeline at `backend/breast_cancer_model.pkl` or set `MODEL_PATH` to point to another pickle before starting the server.

**Run:**
```bash
uvicorn backend.app:app --reload --port 8000
```
Endpoints: `GET /health` for readiness, `POST /predict` for the 10-feature JSON payload returning `{ prediction, probability, reasons }`.

**(Optional) Train/refresh the model:**
```bash
pip install -r backend/training_requirements.txt
python backend/train_model.py
```
The script mirrors the notebook logic and writes a ready-to-serve pickle to `backend/breast_cancer_model.pkl` by default. Override with `--output` or `MODEL_PATH` if needed.

## Frontend
**Requirements:** Node.js 18+.

**Setup:**
```bash
cd frontend
npm install
```
If the API is not at `http://localhost:8000`, set `VITE_API_URL` (e.g., `echo VITE_API_URL=http://127.0.0.1:8000 > .env.local`).

**Run:**
```bash
npm run dev
```
Open the printed Vite URL (default http://localhost:5173) to enter feature values and view predictions plus ranked explanations.

## Git hygiene
`.gitignore` excludes virtual environments, `node_modules`, notebooks, and pickle/model artifacts so you can push only the frontend/backend source code to GitHub. Keep large artifacts (local `.venv`, `frontend/node_modules`, model `.pkl`) locally and regenerate them as needed.
