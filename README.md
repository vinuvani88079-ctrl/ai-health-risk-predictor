# ai-health-risk-predictor
Ai powered system that predicts health risk and provides personnalized prevention and intervention guidance
# AI Health Risk Predictor and Prevention Coach

Full-stack beginner-friendly project with:

- React frontend
- Node.js + Express backend
- Python-based dummy ML prediction logic
- MongoDB persistence when a database is available
- Personalized recommendation engine
- Dummy wearable data simulation
- Simple health trend dashboard

## Project Structure

```text
frontend/
  src/
    components/
    pages/
    services/    index.js

backend/
  controllers/
  routes/
  models/
  services/
  ml_model/
  server.js
```

## Backend Setup

```bash
cd backend
npm install
copy .env.example .env
npm run dev
```

The backend runs at:

```text
http://localhost:5000
```

MongoDB is optional for local testing. If MongoDB is not running, the API still works, but predictions are not saved.

Main APIs:

- `POST /predict`
- `GET /recommendations`

## Frontend Setup

Open a second terminal:

```bash
cd frontend
npm install
npm start
```

The React app runs at:

```text
http://localhost:3000
```

## Python ML Logic

The backend calls:

```text
backend/ml_model/predict.py
```

It uses simple rule-based dummy logic to return:

- `riskScore`
- `riskLevel`
- `explanation
