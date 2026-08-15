# Study Coach

An adaptive AI quiz app that turns any topic into a personalized study session. Tell it what you're learning, and it generates multiple-choice questions on the fly, adjusts difficulty based on how you're doing, and wraps up with a coaching summary of what to review next.

Built as a lightweight full-stack app: a static frontend talking to a small Express backend, which proxies requests to an LLM API (Groq by default) so the API key never touches the browser.

## Features

- **Adaptive difficulty** — gets harder when you're doing well, backs off and revisits concepts you missed
- **Any topic** — paste in a subject, a set of notes, or just a phrase like "the Krebs cycle"
- **Session summary** — a short coaching note plus concrete next steps once you finish
- **No exposed API key** — all LLM calls go through the backend, never the browser

## Tech stack

- Node.js + Express (backend proxy)
- Vanilla HTML/CSS/JS (frontend, no build step)
- [Groq API](https://console.groq.com) (free tier, `llama-3.3-70b-versatile`) — swappable for any chat-completions-style API

## Getting started

### 1. Clone and install

```bash
git clone https://github.com/your-username/study-coach.git
cd study-coach
npm install
```

### 2. Add your API key

Copy the example env file and fill in a free Groq API key from [console.groq.com/keys](https://console.groq.com/keys):

```bash
cp .env.example .env
```

```
GROQ_API_KEY=your-key-here
PORT=3000
```

### 3. Run it

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project structure

```
study-coach/
├── server.js          # Express server, holds the API key, proxies LLM requests
├── package.json
├── .env.example
└── public/
    └── index.html      # the app itself
```

## License

MIT
