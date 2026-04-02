# Deploy Frontend on Render

## Quick Deploy

1. Push this repo to GitHub
2. Go to https://render.com/new
3. Select **"Static Site"**
4. Connect this repo
5. Set:
   - Build Command: `npm install && npm run build`
   - Publish Directory: `dist`
6. Add env var: `VITE_API_URL=<your-backend-url>`
7. Deploy! ✅

Done in 5 minutes.
