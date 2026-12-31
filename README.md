# Cascade (web app)

**Log your day in under a minute and see the one thing holding you back.**

![React](https://img.shields.io/badge/React-20232A?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square)

### 👉 [Open the live app](https://cascadeaimanager.netlify.app/)

## How it works

```mermaid
flowchart LR
    I[Daily check-in<br/>sleep, mood, work, money] --> S[Scores for body, mind,<br/>work and money]
    S --> B[Biggest bottleneck]
    B --> A([One thing to<br/>do next])
```

## Screens

| | |
|---|---|
| 📊 **Dashboard** | Your scores, a 7-day chart and today's bottleneck |
| 🎚️ **Daily input** | Sliders for the day's numbers |
| 🗺️ **Life map** | How one habit affects another |

## Run it

```bash
git clone https://github.com/btanmay1/cascade-ai-frontend && cd cascade-ai-frontend
npm install
npm run dev
```

> Hackathon prototype. The chart shows sample values until you have a history.

⚙️ Backend: [cascade-ai-backend](https://github.com/btanmay1/cascade-ai-backend)
