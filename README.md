# 🩺 Medical Chatbot API v2.0 — BioBERT + Triage

## Architecture
```
User message
    │
    ▼
Session State Machine (session_manager.py)
    │   GREETING → COLLECTING → FOLLOW_UP_DURATION
    │   → FOLLOW_UP_SEVERITY → FOLLOW_UP_EXTRA → CLASSIFYING → DONE
    ▼
BioBERT Classifier (predictor.py)
    │   dmis-lab/biobert-base-cased-v1.2
    │   Fine-tuned on Symptom2Disease.csv (24 diseases)
    ▼
Triage Engine (triage_engine.py)
    │   Symptom-severity.csv weights (1–7)
    │   + Duration modifier
    │   + Self-reported severity
    │   + Rule-based critical override
    ▼
Response: disease + confidence + severity (LOW/MEDIUM/HIGH) + specialty
```

## Setup

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Download Symptom-severity.csv
- Go to: https://www.kaggle.com/datasets/faizanisar/symptom-severity
- Download `Symptom-severity.csv`
- Place at: `data/Symptom-severity.csv`

### 3. Train BioBERT on Google Colab
- Open `training_biobert.ipynb` in Google Colab
- Select Runtime → Change runtime type → **GPU (T4)**
- Upload `Symptom2Disease.csv` and `Symptom-severity.csv` when prompted
- Run all cells (~15 minutes)
- Download `biobert_disease_model.zip`
- Unzip to `app/models/biobert_disease_model/`

### 4. Run the API
```Anaconda prompt
python run.py
```

### 5. Open API docs
```
http://localhost:8002/docs
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/chat/start` | Start new conversation |
| POST | `/chat` | Send message |
| POST | `/chat/reset` | Reset session |
| GET | `/chat/history?session_id=...` | Conversation history |
| GET | `/chat/status` | Health check |



## Setup for backend laravel

```bash
# 1. Install PHP dependencies
composer install

# 2. Copy and configure environment
cp .env.example .env
php artisan key:generate

# 3. Create MySQL database
mysql -u root -p -e "CREATE DATABASE mediassist CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# 4. Run migrations + seed demo data
php artisan migrate --seed

# 5. Start development server
php artisan serve --port=8000
```

## Setup for frontend react

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env

# 3. Run development server
npm run dev
# App runs on http://localhost:3000
```

## Notes
- This system is for informational purposes only
- Not a substitute for professional medical diagnosis
- 24 diseases from Symptom2Disease dataset only
