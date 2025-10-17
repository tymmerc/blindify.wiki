🏗️ Architecture
================

📦 Project Structure
--------------------

Project layout::

   blindify/
   ├─ frontend/        → React (Vite) + TailwindCSS
   ├─ backend/         → Node.js (Express)
   ├─ ai-service/      → Python (FastAPI)
   └─ database/        → PostgreSQL schema and scripts

---

🧩 Backend (Node.js)
--------------------

**Main folders**

- ``routes/`` → API endpoints  
- ``controllers/`` → Gameplay and business logic  
- ``services/`` → External API calls (Spotify)  
- ``db/`` → Database connection and SQL migrations  

**Core endpoints**

- ``POST /api/games`` → Create a new game  
- ``POST /api/answers`` → Validate a user's answer  
- ``GET /api/results/:id`` → Return final scores  

**Tech stack**

- Express.js  
- PostgreSQL  
- Axios (for Spotify API)  

---

🎨 Frontend (React + Tailwind)
------------------------------

**Main folders**

- ``pages/`` → App routes (Home, Play, Results, Profile)  
- ``components/`` → Reusable UI elements  
- ``services/`` → API communication layer (Axios)  

**Reusable components**

- ``Timer`` → Countdown component  
- ``Navbar`` → Navigation header  
- ``ScoreCard`` → Score display  
- ``Modal`` → Popup and alerts  

**Tech stack**

- React (Vite)
- TailwindCSS
- Framer Motion (animations)
- Recharts (statistics visualization)

---

🤖 AI Service (Python)
----------------------

**Purpose**

Handles smart playlist generation, difficulty adaptation, and hint generation using AI.

**Main modules**

- ``analyzer.py`` → Extracts Spotify audio features  
- ``cluster.py`` → Groups songs by energy and mood (K-Means)  
- ``hints.py`` → Generates textual hints using GPT-4  
- ``routes.py`` → FastAPI endpoints  

**API Endpoints**

- ``POST /analyze-track`` → Analyze song features and store metadata  
- ``GET /recommend-playlist/{user_id}`` → Suggest a playlist adapted to player behavior  
- ``GET /generate-hint/{track_id}`` → Generate clue text for a song  

---

🧠 Data Flow
------------

1. User logs in with Spotify  
2. Backend retrieves liked tracks → stores metadata in PostgreSQL  
3. AI microservice analyzes features → clusters songs  
4. Backend sends selected tracks to frontend for quiz generation  
5. Player interacts → responses and scores recorded in DB  
6. Results are displayed and stored for stats visualization  

---

⚙️ System Integration
---------------------

+----------------+        +----------------+        +-------------------+
|   Frontend     | -----> |    Backend     | -----> |   PostgreSQL DB   |
| (React + API)  | <----- | (Express API)  | <----- |   Game Storage    |
+----------------+        +----------------+        +-------------------+
         |                        |
         |                        |
         |------>  AI Service  <---|
               (FastAPI + GPT-4)
