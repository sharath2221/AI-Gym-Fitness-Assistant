# 🏋️ AI Gym & Fitness Assistant

An AI-powered fitness ecosystem that combines computer vision, conversational AI, behavioral analytics, and smart recommendations to provide a personalized fitness experience.

The project integrates workout tracking, diet planning, habit prediction, virtual coaching, and performance analytics into a single platform using **FastAPI**, **Next.js**, **MediaPipe**, and **OpenAI**.

---

## 🚀 Features

### 🤖 AI Gym Trainer
- Real-time pose estimation using MediaPipe
- Bicep curl detection and repetition counting
- Exercise form feedback
- Live performance tracking

### 🥗 AI Dietician
- Personalized diet plans
- BMI-based recommendations
- Weight goal analysis
- Grocery list generation
- OpenAI-powered responses with fallback support

### 💬 Virtual Gym Buddy
- AI-powered conversational fitness assistant
- Sentiment analysis
- Personalized motivational replies
- Chat history support

### 📈 AI Habit Tracker
- Predicts workout skipping probability
- Behavioral analysis
- Personalized motivational nudges

### 🏋️ Gym Recommendation Engine
- Goal-based workout programs
- Gym recommendations
- Personalized fitness suggestions

### 📊 Performance Dashboard
- Global Performance Score
- Pose Accuracy
- Diet Adherence
- Workout Consistency
- Weekly progress analytics

### 📡 Smart Gym (IoT Simulation)
- Live WebSocket updates
- Heart Rate Monitoring
- RPM Tracking
- Resistance Levels
- Calories Burned Estimation

---

# 🛠 Tech Stack

## Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS
- Recharts

## Backend
- FastAPI
- SQLAlchemy
- JWT Authentication
- WebSockets

## AI / Machine Learning
- MediaPipe
- OpenCV
- NumPy
- OpenAI API
- Pydantic

## Database
- SQLite (Development)

---

# 📂 Project Structure

```
AI-Gym-Fitness-Assistant
│
├── backend
│   ├── main.py
│   ├── ai_module.py
│   ├── cv_module.py
│   ├── habit_tracker.py
│   ├── recommendation_engine.py
│   ├── auth.py
│   ├── crud.py
│   ├── models.py
│   ├── schemas.py
│   └── requirements.txt
│
├── frontend
│   ├── src
│   ├── public
│   ├── package.json
│   └── next.config.ts
│
└── README.md
```

---

# ⚙️ Installation

## Clone the repository

```bash
git clone https://github.com/shreyaagp/AI-Gym-Fitness-Assistant.git
cd AI-Gym-Fitness-Assistant
```

---

## Backend Setup

```bash
cd backend

python -m venv venv

source venv/bin/activate      # macOS/Linux

pip install -r requirements.txt

uvicorn main:app --reload
```

Backend runs on

```
http://localhost:8000
```

---

## Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Frontend runs on

```
http://localhost:3000
```

---

# 🔐 Environment Variables

Create a `.env` file inside the `backend` directory.

```
OPENAI_API_KEY=your_api_key
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

---

# 📡 API Endpoints

| Method | Endpoint | Description |
|----------|--------------------------|-----------------------------|
| POST | `/signup` | Register User |
| POST | `/token` | Login |
| POST | `/api/chat` | Virtual Gym Buddy |
| POST | `/api/diet` | Generate Diet Plan |
| POST | `/api/habit/predict` | Predict Workout Skipping |
| POST | `/api/recommend` | Gym Recommendation |
| GET | `/api/performance` | Performance Analytics |
| GET | `/health` | Health Check |
| WebSocket | `/ws/trainer` | Live Pose Detection |
| WebSocket | `/ws/iot` | Smart Gym Simulation |

---

# 📸 Screenshots

Coming Soon

- Dashboard
- Workout Detection
- Virtual Gym Buddy
- Diet Recommendation
- Performance Analytics

---

# 🔮 Future Enhancements

- Multiple exercise detection
- Real IoT integration using MQTT
- MongoDB/PostgreSQL support
- Wearable device integration
- Workout history analytics
- Cloud deployment
- AI workout generation
- Fitness challenge system

---

# 👨‍💻 Author

**Sharath Gurubasavaraj Jambigi**

Computer Science Engineering Student

National Institute of Engineering, Mysore

---

 