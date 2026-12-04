# ♟️ rChessMistry — by TheRJHub

> *"Where Every Move Tells a Story"*

A premium full-stack Chess mobile application built with React Native (Frontend) and Java Spring Boot (Backend), featuring multiple game modes, bot difficulty levels, user profiles, and a sleek e-commerce-style UI.

---

## 🏗️ Tech Stack

| Layer | Technology |
|---|---|
| Mobile App | React Native (Expo) |
| Backend API | Java Spring Boot |
| Database | H2 (dev) / PostgreSQL (prod) |
| Admin Data | Google Sheets API v4 (optional) |
| Chess Engine | chess.js (move rules) + Stockfish (bot moves, via the stockfish.online API) |
| Auth | JWT Tokens + BCrypt |

---

## 📁 Project Structure

```
rChessMistry/
├── backend/          ← Spring Boot Java API
│   ├── src/main/java/com/therjhub/rchessmistry/
│   │   ├── controller/
│   │   ├── service/
│   │   ├── model/
│   │   ├── repository/
│   │   ├── config/
│   │   └── dto/
│   └── src/main/resources/
└── frontend/         ← React Native Expo App
    └── src/
        ├── screens/
        ├── components/
        ├── context/
        ├── services/
        ├── navigation/
        └── hooks/
```

---

## 🚀 Quick Start

### Backend
```bash
cd backend
mvn spring-boot:run
# Runs on http://localhost:8080
```

### Frontend
```bash
cd frontend
npm install
npx expo start
```

---

<!-- Screenshots: add PNGs to docs/screenshots/, then uncomment this block.
## 📸 Screenshots

| Home | Game board | Profile |
|---|---|---|
| ![Home](docs/screenshots/home.png) | ![Board](docs/screenshots/board.png) | ![Profile](docs/screenshots/profile.png) |

| Challenges | Leaderboard | Themes |
|---|---|---|
| ![Challenges](docs/screenshots/challenges.png) | ![Leaderboard](docs/screenshots/leaderboard.png) | ![Themes](docs/screenshots/themes.png) |

---
-->

## 🎮 Features

**Game modes**
- ♟️ **Manual Play**: two players on the same device
- 🤖 **Bot play** at three levels (**Easy**, **Hard**, **Unbeatable**), powered by Stockfish at different search depths
- 💡 **Classic Mode**: guided play with move hints

**On the board**
- ✅ Full legal-move checking with chess.js: check, checkmate, stalemate and draw detection
- 👑 Pawn promotion picker
- 🎯 Tap-to-select with legal-move highlights

**Player & progress**
- 🔐 Register / login with **JWT** auth and **BCrypt**-hashed passwords; live username availability check
- 👤 **Profile** with photo upload, display name and **W / L / D stats**
- 📜 **Game history**: every finished game is saved to the backend
- 🏆 **Leaderboard** ranked by wins
- 🧩 **Chess challenges / puzzles**, filterable by difficulty

**App**
- 🌙 **Dark / Light / Grey themes**, saved on the device
- 💬 In-app **feedback** screen
- 📊 Optional **Google Sheets** integration for admin data (see SETUP.md)

---

## 🗺️ Roadmap

- [ ] Online multiplayer (two devices) over WebSockets
- [ ] Game clock / timed modes (bullet, blitz, rapid)
- [ ] Post-game analysis with Stockfish evaluation per move
- [ ] Rating system (Elo) on the leaderboard
- [ ] Daily puzzle and puzzle streaks
- [ ] Run Stockfish on the backend instead of a third-party API
- [ ] PostgreSQL profile for production + Docker for the backend
- [ ] Publish an Android build (EAS)
