# YouTube Ad Revenue Predictor (Streamlit)

A Streamlit web app that predicts **YouTube ad revenue (USD)** from video engagement metrics using a pre-trained scikit-learn model.

## What this project does
- Loads a trained regression model (`model.pkl`) and a scaler (`scaler.pkl`).
- Takes user inputs (views, likes, comments, etc.).
- Scales features and predicts ad revenue.

## Files in this repository
- `app.py` — Streamlit UI + inference code
- `model.pkl` — trained regression model
- `scaler.pkl` — fitted `StandardScaler` used during training
- `youtube_ad_revenue_dataset (2).csv` — dataset used to train the model (optional for running the app)

## Project structure
```text
.
├── app.py
├── model.pkl
├── scaler.pkl
└── README.md
```

## Local setup
### 1) Install dependencies
```bash
pip install -r requirements.txt
```

> If you don’t have `requirements.txt` yet, create it using the section below.

### 2) Run the Streamlit app
```bash
streamlit run app.py --server.port 8501
```
Then open the URL shown in the terminal (usually `http://localhost:8501`).

## Create `requirements.txt` (if missing)
Create a file named `requirements.txt` with:
```txt
streamlit
numpy
scikit-learn
pandas
```

## Deployment
### Streamlit Community Cloud (recommended)
1. Create a GitHub repository.
2. Push all files:
   - `app.py`
   - `model.pkl`
   - `scaler.pkl`
   - `requirements.txt`
   - `README.md`
3. Go to **https://streamlit.io/cloud** → **New app**.
4. Connect your GitHub repo → Deploy.

## Notes / troubleshooting
- The model + scaler were trained with **11 input features**.
- If you see a feature-size error (e.g., scaler expecting 11 features), ensure your Streamlit inputs produce the same feature vector shape.

## Journey summary
This project started with building a Streamlit app, validating that `app.py` contained runnable Streamlit code, then correcting a feature-shape mismatch between the user inputs and the saved `StandardScaler`/model.

---
### Author
Put your name here

