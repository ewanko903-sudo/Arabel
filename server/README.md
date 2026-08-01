# Server (server/)

This is the Node.js + Express backend for Arabel. It uses SQLite for storage and stores uploaded files in server/uploads.

Required environment variables
- SERVER_PORT=3000
- SQLITE_PATH=./server/data/database.sqlite
- UPLOAD_DIR=./server/uploads
- JWT_SECRET=change_me
- NODE_ENV=development

Quick start (development)
1. From repository root:
   cd server
   npm install

2. Configure .env
   Copy the root .env or create server/.env with the variables above.

3. Database migrations
   If migration scripts are included, run:
   npm run migrate
   npm run seed   # optional

4. Start server
   npm run dev   # or: npm start

Upload and data paths
- Uploaded files are written to UPLOAD_DIR (default ./server/uploads). Ensure this directory exists and is writable.
- SQLite DB file is at SQLITE_PATH. Commit the DB file only if intended (usually ignored in .gitignore).

Notes for reviewers
- Verify authentication (signup/login) flows and JWT_SECRET usage.
- Check file upload handling and size/type validation for attachments.
- Confirm only the letter creator can edit their letter.

Useful commands
- Run tests: npm test (if available)
- Lint: npm run lint

