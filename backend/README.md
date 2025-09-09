# SEBI Guardian AI - Backend

## Overview
Open-source preventive fraud detection backend (Express + MongoDB) with simulated AI modules for behavioral biometrics, social contagion, emotional manipulation (NLP), deepfake heuristics, and Yahoo Finance market data.

## Tech Stack
- Node.js, Express.js
- MongoDB, Mongoose
- JWT Auth, bcrypt, multer, cors, dotenv
- Python helpers: yfinance, pandas, numpy, scikit-learn, tensorflow, nltk, opencv-python (simulated for MVP)
- Docker (optional)

## Requirements
- Node.js 18+
- MongoDB (local or Atlas) OR Docker
- Python 3.9+ (optional; for market script)

## Environment (.env)
`
PORT=5000
MONGO_URI=mongodb://localhost:27017/guardian
JWT_SECRET=changeme
NODE_ENV=development
PYTHON_PATH=python
UPLOAD_DIR=uploads
`

## Install & Run (Local)
`ash
cd backend
npm install
npm run dev
# or: npm start
`

## Python Requirements
File: ackend/requirements.txt
`
yfinance
pandas
numpy
scikit-learn
tensorflow
nltk
opencv-python
`
Install (optional):
`ash
python -m pip install -r requirements.txt
`

## API Base
http://localhost:/api (default: http://localhost:5000/api)

## Routes
- Auth: POST /api/signup, POST /api/login, POST /api/logout
- User: GET /api/user/:id/dashboard
- Behavior: POST /api/user/:id/behavior, GET /api/user/:id/behavior
- Social: GET /api/fraud/social-alerts?userId=:id, POST /api/community/connect
- Emotion: POST /api/fraud/emotional-alerts { text }
- Deepfake: POST /api/fraud/deepfake-check (form-data: media)
- Market: GET /api/marketdata/:symbol, GET /api/marketdata/:symbol/history
- Interventions: GET /api/intervention/:userId, POST /api/intervention/:userId/complete
- Reports: GET /api/reports/user/:id, GET /api/reports/community
- Community: CRUD /api/community/posts

## Scripts
- scripts/fetch_market_data.py  python scripts/fetch_market_data.py --symbol TCS.NS
- scripts/seed_all.js  
pm run seed

## Docker
- ackend/Dockerfile
- ackend/docker-compose.yml
`ash
cd backend
docker compose up --build
`

## Notes
- AI logic is simulated; replace with real models later.
- CORS allows http://localhost:3000 by default.

