# Client (client/)

React + Vite frontend for Arabel.

Environment variables
- VITE_API_URL=http://localhost:3000    # URL of the server API (use http://localhost:3000 in development)

Quick start
1. From repository root:
   cd client
   npm install
   npm run dev

2. Build for production
   npm run build
   npm run preview    # serve production build locally

Ports
- Vite dev server: http://localhost:5173 (default)

Notes
- Ensure VITE_API_URL points to the backend API in development and production.
- If the app uses client-side routing, configure your local server or preview to support SPA fallback.

