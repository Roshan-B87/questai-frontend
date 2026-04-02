# QuestAI Frontend

React 19 + Vite frontend for QuestAI - Intelligent AI campus assistant.

## Quick Start

```bash
npm install
npm run dev
```

Visit http://localhost:5173

## Environment Variables

Create `.env.local`:
```env
VITE_API_URL=http://localhost:8000
```

## Deploy to Vercel

1. Push this repo to GitHub: `https://github.com/YOUR_USERNAME/questai-frontend`
2. Go to https://vercel.com/new
3. Import this repo
4. Add environment variable: `VITE_API_URL=<your-railway-backend-url>`
5. Deploy

## Build

```bash
npm run build
npm run preview
```

Output in `dist/`
