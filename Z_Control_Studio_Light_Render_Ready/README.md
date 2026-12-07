# Z-Control Studio — Light Professional Edition

A Render-ready Flask application for three digital-control workflows:

1. Pole-Zero Analysis in the Z-plane
2. Continuous Plant Discretization using Zero-Order Hold (ZOH)
3. Digital PID Controller Design

## Run locally on Windows (PowerShell)

1. Extract the ZIP.
2. Open the extracted project folder in VS Code. `app.py` and `requirements.txt` must be visible in the Explorer root.
3. Run:

```powershell
py --version
py -m pip install --upgrade pip
py -m pip install -r requirements.txt
py app.py
```

4. Visit <http://127.0.0.1:5000>.

If pip is missing, run `py -m ensurepip --upgrade`, then repeat the installation command.

## Deploy to Render

### Option A — Deploy using the included Blueprint

1. Upload this project to a GitHub repository. The repository root must contain `app.py`, `requirements.txt`, `Procfile`, `runtime.txt`, and `render.yaml`.
2. Sign in to Render and choose **New + → Blueprint**.
3. Connect the GitHub repository and select it.
4. Render reads `render.yaml` and creates the web service. Confirm the service settings and deploy.
5. When deployment finishes, open the `onrender.com` URL shown on the Render dashboard.

### Option B — Create a Web Service manually

1. Push the extracted project files to GitHub.
2. In Render, choose **New + → Web Service** and connect the repository.
3. Set **Runtime** to Python.
4. Set **Build Command** to:

   `pip install -r requirements.txt`

5. Set **Start Command** to:

   `gunicorn app:app --workers 1 --threads 4 --timeout 120`

6. Choose the Free plan if desired, then click **Create Web Service**.

The app includes `/health` as a health-check endpoint. `runtime.txt` selects Python 3.11.11. The application binds to Render's assigned port when run directly, and Gunicorn is used for production deployment.

## Input notes

- Enter polynomial coefficients in descending powers, separated by commas (example: `1,-0.6`).
- The first denominator coefficient must be non-zero.
- Sampling period must be positive.
- PID simulation sample count must be between 2 and 5000.
- The calculations are intended for educational engineering analysis.

## Important deployment note

Render's local filesystem is ephemeral. Generated graph images are temporary and may be replaced when another analysis is run or when the service restarts. This project does not require a database.
