# Brain-Wave (React Quiz App)

An interactive quiz web application built with **React**, **Context API**, a **simulated authentication flow**, and live trivia questions fetched from **OpenTDB (`opentdb.com`)**, designed for structured Q&A sessions, progress tracking, and instant score summaries.

Live Demo: https://brain-wave-quiz-app.vercel.app

---

## Key Features

- **Simulated Authentication Flow**: Sign-in/session gating simulated for demo access and user quiz state separation.
- **OpenTDB Question Fetching**: Dynamically loads quiz questions from the [Open Trivia Database API](https://opentdb.com/).
- **Interactive Quiz Engine**: Step-by-step question navigation, answer selection, timer/progress tracking, and final score breakdown.
- **Global State Management**: Centralized quiz status, active question index, points, fetched questions, and simulated auth state powered by React Context API.
- **Responsive UI**: Clean, distraction-free layout across desktop and mobile viewports.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Front-End** | React, Context API, JavaScript (ES6+), CSS |
| **External API** | OpenTDB API (`opentdb.com`) |
| **Deployment** | Vercel |
| **Tooling** | Git / GitHub |

---

## Project Structure

```text
brain-wave/
├── public/
├── src/
│   ├── components/     # Question cards, timer, progress bar, auth views
│   ├── contexts/       # Quiz & simulated authentication Context providers
│   ├── services/       # OpenTDB API fetching utilities
│   ├── hooks/          # Custom hooks for quiz & auth logic
│   ├── App.jsx
│   └── main.jsx
├── index.html
└── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** (LTS recommended) and `npm`
- Network access to `opentdb.com`

### 1. Clone & Install

```bash
git clone <your-brain-wave-repo-url>
cd brain-wave
npm install
```

### 2. Run Locally

```bash
npm run dev
```

### 3. Build for Production

```bash
npm run build
npm run preview
```

---

## Notes

- Authentication in this project is simulated for demonstration purposes; move auth verification and session persistence to a real backend/BaaS before production use.
- Trivia questions are sourced from OpenTDB (`opentdb.com`), so rate limits or temporary API responses may affect question loading.

---

## Author

**Moaz Khaled** — Junior Front-End Developer (React Ecosystem & CS Undergraduate)  
GitHub: [moazkhaleddev-pixel](https://github.com/moazkhaleddev-pixel)