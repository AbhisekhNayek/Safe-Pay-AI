# 🛡️ SafePay AI — Real-Time Fraud Detection & Transaction Risk Scoring  

## 📖 Overview  
SafePay AI is a **Zero-Trust fraud detection engine** that scores transactions in **real time** using device signals, behavioral biometrics, and anomaly detection 🧠.  

✨ **Prototype Includes:**  
- ⚡ **Risk Scoring API** (FastAPI / Express)  
- 🧪 **Transaction Simulator**  
- 💻 **React Demo App + Admin Dashboard**  
- 👤 **Face Verification Microservice** (OpenCV or Cloud Face API — optional)  

---

## 🛠️ Tech Stack  

| Layer        | Technology |
|--------------|------------|
| Frontend      | ⚛️ React (Vite / Next.js) |
| Backend       | 🐍 Python FastAPI / Node.js Express |
| ML Engine     | 🤖 scikit-learn / IsolationForest / PyTorch |
| Database      | 🗄️ MongoDB Atlas / PostgreSQL |
| Authentication| 🔐 JWT |
| Hosting       | ☁️ Vercel (frontend) / Render / Heroku (backend) |

---

## 📂 Repo Structure  

```
/safepay-ai
├─ 📄 README.md
├─ 🎨 frontend/            # React demo & admin dashboard
├─ 🧩 backend/             # FastAPI risk scoring + auth
│  ├─ app/
│  ├─ models/
│  └─ requirements.txt
├─ 🏎️ simulator/           # transaction simulator (node/python)
├─ 🧠 ml/                  # feature engineering + model training
├─ 🗺️ diagram.mmd
└─ 📜 LICENSE
```

---

## ⚡ Quickstart (Local)  

### ✅ Prerequisites  
- 🟢 Node 18+  
- 🐍 Python 3.10+  
- 🗄️ MongoDB locally or Atlas connection  

---

### 🖥️ Backend (FastAPI)  

```bash
cd backend
python -m venv .venv
source .venv/bin/activate     # windows: .venv\Scripts\activate
pip install -r requirements.txt
export DATABASE_URL="mongodb://..."
export JWT_SECRET="your_jwt_secret"
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

---

### 🎨 Frontend (React)  

```bash
cd frontend
npm install
npm run dev
```

---

### 🏎️ Simulator (Generate Transactions)  

```bash
cd simulator
# node or python script to POST simulated transactions to backend
node send_transactions.js
```

---

## 🔑 Environment Variables  

| Variable         | Description                          |
|------------------|--------------------------------------|
| `DATABASE_URL`    | MongoDB/Postgres connection string   |
| `JWT_SECRET`      | Secret for token signing             |
| `FACE_API_KEY`    | (Optional) Cloud face verification   |
| `ML_MODEL_PATH`   | Path to trained ML model             |

---

## 🎥 Demo Script (≤5 min)  

1️⃣ Open React Demo App → Home Page → Create Account  
2️⃣ Low-risk transaction → ✅ Success with normal OTP  
3️⃣ Medium-risk transaction → 🔄 Adaptive auth (Face Verification)  
4️⃣ High-risk transaction → 🚫 Blocked + Admin Alert  
5️⃣ Admin Dashboard → 📊 Real-time alerts + risk analytics  

---

## 🏰 Zero-Trust Blueprint (Summary)  

- 🧍 **Identity** → JWT + Face Match  
- 📱 **Device/Session** → Device signals, Geo-fencing, Posture Checks  
- 🔒 **Data** → Tokenized QR payloads, Encryption at Rest  
- 🌐 **Workload/API** → API Gateway, Rate Limits, Anomaly Detection  

---

## 📜 License  
MIT License  

---

## 👤 Contact  
Abhisekh Nayek — ✉️ `abhisekhnayek1l@example.com`  
