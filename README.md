# Spam and URL Classifier

A Flask web application for classifying text messages as spam or ham and URLs as phishing or safe. The project includes training datasets, saved scikit-learn model artifacts, a browser interface, and example Flask scripts.

## Features

- Browser-based message and URL classification
- JSON API endpoints for programmatic use
- Pretrained TF-IDF and classification model files
- CSV datasets for message and URL classification
- Keyword fallback classification in the Flask examples

## Project Structure

```text
spamclassifier/
├── scripts/
│   ├── app002.py             # Local Flask app (port 8000)
│   ├── app003.py             # Render-oriented Flask app
│   ├── 11.py                 # Message model training example
│   ├── requirements.txt      # Python dependencies
│   ├── dataset/              # Message and URL datasets
│   ├── models/               # Saved model and vectorizer artifacts
│   ├── templates/index.html  # Web interface
│   └── static/               # Static web assets
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or newer
- `pip`

### Installation

```bash
git clone https://github.com/Aadhithyan-123/spamclassifier.git
cd spamclassifier/scripts
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the virtual environment with:

```powershell
.venv\Scripts\activate
```

### Run the Local App

```bash
python app002.py
```

Open `http://localhost:8000` in a browser.

## API

### Classify a Message

```http
POST /classify_message
Content-Type: application/json

{
  "message": "Congratulations! You won a free prize."
}
```

Response:

```json
{
  "prediction": "Spam"
}
```

### Classify a URL

```http
POST /classify_url
Content-Type: application/json

{
  "url": "https://example.com/verify-account"
}
```

Response:

```json
{
  "prediction": "Phishing"
}
```

Both endpoints return HTTP 400 when their input is empty and HTTP 500 for server-side classification errors.

## Model Files

Pretrained artifacts are stored in `scripts/models/`, including:

- `spam_classifier_model.joblib` and `tfidf_vectorizer.joblib` for message classification
- `url_classifier.pkl` and `tfidf_vectorizer.pkl` for URL-related work
- Additional `.pkl` variants used by the example training and classifier scripts

Some of the example scripts contain machine-specific absolute paths from the original development environment. Update those paths to point to `scripts/models/` when running on another machine or deploying the app.

## Datasets

The datasets are under `scripts/dataset/`:

- `messages.csv` - raw message samples
- `cleaned_messages.csv` - cleaned message samples
- `balanced_urls.csv` - URL samples for URL classification

## Deployment

`app003.py` is structured for hosted deployments and reads the `PORT` environment variable, defaulting to 10000. A typical process command is:

```bash
gunicorn --bind 0.0.0.0:$PORT scripts.app003:app
```

Update the model paths in `app003.py` and verify that the referenced artifacts are included in the deployment before starting the service.

## Disclaimer

This project is intended as a learning and demonstration tool. Keyword and machine-learning predictions are not guaranteed to identify every phishing attempt or spam message. Do not rely on it as the sole security control.
