# Orbex Dialer — Full-stack MVP

A starter web application for a multi-agent dialer. Includes authentication, role-based access, contacts, call logs, conversations and a messaging queue.

## Requirements
- Node.js 20+
- PostgreSQL database
- GitHub repository
- Later: 3CX instance and a supported SMS/WhatsApp provider

## Setup
1. Copy `server/.env.example` to `server/.env` and fill in values.
2. Create a PostgreSQL database and set `DATABASE_URL`.
3. From the repository root run:
   ```bash
   npm install
   npm run db:push -w server
   npm run seed -w server
   npm run dev
   ```
4. Open the Vite URL shown in the terminal.

Seed admin login:
- Email: `admin@orbex.local`
- Password: `ChangeMe123!`

Change the seeded password immediately. This is a development starter, not a production deployment.

## GitHub-only editing
Create the repository, then use **Add file → Upload files** to upload the extracted project. GitHub stores the source code; it does not run the app. A Node.js host and managed PostgreSQL database are needed to make it live.

## 3CX and messaging
The UI and backend contain integration-ready service boundaries, but no live calls or SMS/WhatsApp are sent yet. 3CX integration depends on your 3CX version, licensing, configured extensions and supported API/client method. Messaging requires a provider account, approved sender/number and credentials. Never put provider secrets in frontend code or commit `.env`.
