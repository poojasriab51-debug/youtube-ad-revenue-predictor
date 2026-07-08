# YouTube Ad Revenue Predictor (Streamlit) 
https://al-ml-youtube-revenue-predictor-app-cuhvpkcyshywo56hnxxe2f.streamlit.app/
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


## Notes / troubleshooting
- The model + scaler were trained with **11 input features**.
- If you see a feature-size error (e.g., scaler expecting 11 features), ensure your Streamlit inputs produce the same feature vector shape.

## Journey summary
This project started with building a Streamlit app, validating that `app.py` contained runnable Streamlit code, then correcting a feature-shape mismatch between the user inputs and the saved `StandardScaler`/model.

---
### Author
AB.poojasri

