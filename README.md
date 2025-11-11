# KitaabVerse v3 - Upload + Deploy Ready

## Local setup
1. Install dependencies:
   ```bash
   npm install
   cd frontend && npm install
   cd ../backend && npm install
   ```
2. Run both servers:
   ```bash
   npm run dev
   ```
3. Frontend: http://localhost:5173
   Backend: http://localhost:4000

## Deploy
### Backend (Render)
- Create new Web Service on Render from GitHub repo (backend folder).
- Build/Start command: `npm start`
- Make sure server exposes port 10000 or default (Render sets PORT env var).
- After deploy, note backend URL and update frontend env REACT_APP_API_URL.

### Frontend (Netlify)
- Create new site from Git, select `frontend` folder.
- Build command: `npm run build`
- Publish directory: `dist`
- In Netlify site settings, set environment variable REACT_APP_API_URL to your deployed backend URL.

## Notes
- Uploaded images are stored in backend/uploads (when hosted, use object storage like AWS S3 for production).
- This starter uses in-memory store for books (reset on server restart). Use a real DB (Mongo/Postgres) for production.
