# Arabel

Arabel is a small letter-sharing app (monorepo). This repository contains a Node/Express backend (server/) and a React + Vite frontend (client/). The app supports signup/login, creating and replying to letters, image attachments, and share links. Uploaded files are stored under server/uploads and the app uses SQLite for storage.

Quick links
- Server: server/
- Client: client/

Quick start (development)
1. Clone the repository
   git clone https://github.com/ewanko903-sudo/Arabel.git
   cd Arabel

2. Configure environment variables
   - Copy .env.example to .env in the project root and fill in values.

3. Start the server
   cd server
   npm install
   # Run DB migrations if provided:
   npm run migrate
   # Optional seed
   npm run seed
   # Start in dev mode (adjust commands per project):
   npm run dev

4. Start the client
   cd ../client
   npm install
   npm run dev    # Vite dev server (default port 5173)

Ports used (convention)
- Server API: http://localhost:3000 (adjust via SERVER_PORT)
- Client dev: http://localhost:5173

Files to check
- server/uploads — where uploaded files (images) are stored
- server/data (or similar) — SQLite file location (see SQLITE_PATH in .env.example)

What to include in PR description
- Short summary of implemented features
- Run instructions (exact commands used to run server/client)
- Required env variables (provide example .env)
- Notes on DB migrations and where uploads are stored

Contributing / contact
- Please open issues for bugs or feature requests.

License
- Add a license file if you plan to publish this project.
