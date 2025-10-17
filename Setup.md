# ⚙️ Setup & Installation

---

## 🧱 Requirements
- Node.js 20+
- PostgreSQL 15+
- Python 3.10+
- Git

---

## 💻 Installation

Clone the project:
`git clone https://github.com/tymeo/blindify.git`
`cd blindify`
--
#🧠 Backend

`cd backend`
`npm install`
`npm run dev`
--
#🎨 Frontend

cd frontend
npm install
npm run dev
--
🤖 AI Service

`cd ai-service`
`pip install -r requirements.txt`
`uvicorn main:app --reload`

#⚙️ Environment Variables
Create .env files in each service.

Backend .env
`DATABASE_URL=postgresql://user:password@localhost:5432/blindify`
`SPOTIFY_CLIENT_ID=your_client_id`
`SPOTIFY_CLIENT_SECRET=your_client_secret`
`AI Service .env`
`OPENAI_API_KEY=your_openai_key`

#✅ Test Launch
Start the backend → `http://localhost:4000`

Start the frontend → `http://localhost:5173`

Start the AI microservice → `http://localhost:8000`

Visit the frontend URL → Login with Spotify







