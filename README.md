# AI HealthConnect — Scaffold

This archive contains a minimal scaffold for the AI HealthConnect platform (frontend, backend, signaling, DB schema, docker-compose).
It's a starting point for a full offline-first healthcare platform.

## Quick start (offline, local)
1. Copy any `.env.example` files to `.env` in backend/frontend/signaling and adjust credentials.
2. Run:
   ```
   docker-compose up --build
   ```
3. Frontend: http://localhost:3000
   Backend: http://localhost:5000
   Signaling: http://localhost:6000

## Contents
- docker-compose.yml
- backend/ (Express + Socket.IO)
- frontend/ (Next.js minimal pages)
- signaling/ (Socket.IO signaling)
- db/schema.sql

This scaffold is intentionally lightweight. It includes the core structure, example routes, Socket.IO, WebRTC signaling hooks, and SQL schema with seed data.

You can extend each service to add full functionality (AI adapters, authentication, ML models, Supabase integration, etc.).
