# Payment Gateway — Developer Console

Monorepo + Module-Based architecture for a secure payment gateway testing console.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vite + React 18 + TypeScript |
| UI Components | shadcn/ui + TailwindCSS |
| State Management | Redux Toolkit + React Query |
| Backend | Express.js + TypeScript |
| Database | MySQL 8.0 + Sequelize ORM |
| Real-time | Socket.IO |
| Job Queue | BullMQ + Redis |
| Monorepo | npm workspaces |

## Project Structure

```
payment-gateway/
├── apps/
│   ├── client/     # React frontend
│   └── server/     # Express backend
├── packages/
│   ├── shared-types/
│   ├── shared-validators/
│   ├── shared-utils/
│   └── shared-constants/
└── package.json    # Root workspace
```

## Getting Started

### Prerequisites
- Node.js 20+
- MySQL 8.0
- Redis 7+

### Setup
1. Copy `.env.example` to `.env` and fill values
2. Run `npm install` at root
3. Create MySQL database: `CREATE DATABASE payment_gateway;`
4. Run migrations: `npm run migrate --workspace=apps/server`
5. Start dev: `npm run dev`

### Available Scripts (root)
- `npm run dev` — Run both client + server concurrently
- `npm run dev:client` — Client only (port 5173)
- `npm run dev:server` — Server only (port 5000)
- `npm run build` — Build both apps
