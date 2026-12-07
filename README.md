# DigiMelody 🎵

A full-stack music streaming web application built with Node.js, Express, MongoDB (GridFS), and a multi-page HTML, CSS, and JavaScript frontend.

---

## 🚀 Features
- 🎧 Browse and stream audio tracks by language and artist
- 🔐 User authentication with JWT (`jsonwebtoken`) and `bcrypt` password hashing
- 📤 Protected audio file uploads stored in MongoDB GridFS via Multer
- 🌐 Multi-page navigation (Language hits, Top artists, Upload, Listen)

---

## 🛠️ Tech Stack
- **Frontend:** HTML, CSS, Vanilla JavaScript
- **Backend:** Node.js, Express.js, Multer
- **Database & Storage:** MongoDB (`GridFSBucket` for audio files)
- **Authentication:** JSON Web Tokens (JWT), `bcrypt`
- **Version Control:** Git & GitHub

---

## ⚙️ Installation & Setup

```bash
git clone https://github.com/Satish1895/DigiMelody.git
cd DigiMelody/backend
npm install
```

Create a `.env` file in `backend/` based on `backend/.env.example`:

```bash
cp .env.example .env
# Fill in PORT, MONGO_URI, DATABASE_NAME, and JWT_SECRET
npm start
```

### Frontend
Open `frontend/index.html` in your browser (or serve the `frontend/` directory with a local static server).
