# Development Agents Guide

## Quick Start

### Available Scripts
- `bun run dev` - Start all apps in development mode
- `bun run dev:web` - Start only the web app
- `bun run dev:server` - Start only the server

### Database Commands
All database operations should be run from the server workspace:
- `bun run db:push` - Push schema changes to database
- `bun run db:studio` - Open database studio
- `bun run db:generate` - Generate Drizzle files
- `bun run db:migrate` - Run database migrations

Database schema files are located in `apps/server/src/db/schema/`

---

## Development Philosophy

### Core Principles
- **Clarity over complexity**: prefer simple and explicit solutions
- **Single responsibility**: each file/function should do one thing well
- **Consistency**: follow established patterns before creating new ones

## Project Architecture

### Monorepo Structure
- **`apps/web/`** - Frontend application (React with React Router)
- **`apps/server/`** - Backend server (Elysia)

### Authentication
- Server auth logic: `apps/server/src/lib/auth.ts`
- Web app auth client: `apps/web/src/lib/auth-client.ts`

### Server Layers
- **`src/api/`** → Endpoints (input/output only, no business logic)
- **`src/services/`** → Business rules and core logic
- **`src/db/`** → Schemas and database queries
- **`src/lib/`** → Utilities (auth, logger, helpers)

### Web Layers
- **`src/components/`** → Reusable, presentational components
- **`src/pages/`** → Route-level pages
- **`src/utils/`** → Helpers and data formatters
- **`src/lib/`** → API client, authentication client, shared libraries

### API Structure
- **oRPC endpoints** → `apps/server/src/api/`
- **Client-side API utils** → `apps/web/src/utils/api.ts`

## Code Standards

### Function Guidelines
- **Small functions**: ideally ≤ 20 lines
- **Explicit naming**: avoid abbreviations
- **No duplication**: if code is copy-pasted, extract to `utils/` or `services/`

### API Design Pattern

Keep endpoints thin by separating concerns:

```typescript
// src/api/presence.ts
app.post("/confirm", ({ body }) => confirmPresence(body));

// src/services/presence.ts
export function confirmPresence(body: ConfirmPresenceDTO) {
  // business logic here
}
```

#### Endpoint Responsibilities
- **Input validation** → in the endpoint
- **Business logic** → in `services/`
- **Database access** → in `db/`

## Development Workflow

### Feature Development Process
1. **Backend first**: define schema + service + endpoint
2. **Frontend second**: consume API via `utils/api.ts`
3. **UI last**: build page/component
4. **Test end-to-end** before commit

### Technical Decisions
- **QR codes/tokens** → always time-based, validated server-side
- **Presence confirmation** → only backend writes attendance
- **Authentication** → use `auth.ts` (never re-implement)

## Pull Request Guidelines

- **One PR = one feature or bugfix**
- Include a short description (what and why)
- Check this document before opening
- Ensure all layers follow the established patterns

---

## Quick Reference

### Common Tasks
- Need to add a new endpoint? Start in `apps/server/src/services/`
- Adding a new page? Create in `apps/web/src/pages/`
- Reusable logic? Extract to appropriate `utils/` directory
- Database changes? Update schema in `apps/server/src/db/schema/`

### Before You Code
1. Does this follow our single responsibility principle?
2. Is the function small and focused?
3. Am I duplicating existing code?
4. Does this fit our established patterns?