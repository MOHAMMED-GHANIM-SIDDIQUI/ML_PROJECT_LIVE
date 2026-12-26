<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/ml-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/ml-light.svg" width="100%" alt="Diabetes Risk Demo. An early ML model with a simple web interface."></picture>

# Diabetes Risk Demo

A Streamlit app that loads a saved scikit-learn model and classifies diabetes risk from patient measurements. The repository also contains notebooks on house price prediction and credit card fraud detection. This is one of my early machine learning projects.

**This is a learning project. It is not medical advice and must not be used for diagnosis or treatment.**

## How it works

```mermaid
flowchart LR
    A["User feature inputs"] --> B["Input validation"]
    B --> C["Saved model artifact"]
    C --> D["Prediction"]
    D --> E["Streamlit result"]
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run DIABETES_PREDICT_webapp.py
```

To test the model from the command line, run `python DIABETES_PREDICTION_SYSTEM.py`.

To run the tests, set `PYTHONPATH=src` and run `pytest -q`.

## Project structure

```text
ML_PROJECT_LIVE/
|-- DIABETES_PREDICT_webapp.py       # Streamlit entrypoint
|-- DIABETES_PREDICTION_SYSTEM.py    # CLI smoke-test entrypoint
|-- requirements.txt
|-- README.md
|-- .gitignore
|-- models/
|   `-- trained_model.sav
|-- notebooks/
|   |-- house_price_prediction.ipynb
|   `-- credit_card_fraud_detection.ipynb
|-- src/
|   `-- diabetes_predictor/
|       |-- app.py                   # UI orchestration
|       |-- config.py                # model path and feature ranges
|       `-- predictor.py             # validation and prediction logic
|-- tests/
|   `-- test_predictor.py
`-- .github/workflows/ci.yml
```
