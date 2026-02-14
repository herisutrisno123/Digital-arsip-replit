# Arsip Digital Pro

## Overview

Arsip Digital Pro is a digital archive management system (document management system) built for Indonesian-language users. It provides functionality for managing digital archives/documents with features including user authentication, archive CRUD operations, category management, trash/restore functionality, audit logging, notifications, and a dashboard with statistics. The application follows a monorepo structure with a React frontend and Express backend sharing types and validation schemas.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Monorepo Structure
The project uses a three-folder monorepo pattern:
- `client/` — React SPA frontend
- `server/` — Express API backend
- `shared/` — Shared TypeScript types, Zod schemas, and route definitions

### Frontend Architecture
- **Framework**: React with TypeScript (no SSR, SPA only)
- **Routing**: Wouter (lightweight client-side router)
- **State Management**: TanStack React Query for server state caching and synchronization
- **UI Components**: shadcn/ui (new-york style) built on Radix UI primitives with Tailwind CSS
- **Forms**: React Hook Form with Zod validation via `@hookform/resolvers`
- **Charts**: Recharts for dashboard visualizations
- **Styling**: Tailwind CSS with CSS variables for theming, custom fonts (Inter for body, Outfit for display headings)
- **Build**: Vite with React plugin, path aliases (`@/` → `client/src/`, `@shared/` → `shared/`)
- **Protected Routes**: Client-side auth guard pattern — redirects to `/auth` if not authenticated

### Backend Architecture
- **Framework**: Express 5 on Node.js
- **Language**: TypeScript, executed via `tsx` in development
- **API Pattern**: RESTful JSON API under `/api/*` prefix
- **Authentication**: Passport.js with Local Strategy, express-session for session management, scrypt for password hashing
- **Session Store**: Memory store (development default) — should use `connect-pg-simple` for production
- **Build**: esbuild bundles server to `dist/index.cjs` for production, Vite builds client to `dist/public/`

### Shared Layer
- **Schema**: Drizzle ORM schema definitions in `shared/schema.ts` define all database tables
- **Validation**: `drizzle-zod` generates Zod insert schemas from Drizzle table definitions
- **Route Contracts**: `shared/routes.ts` defines API route paths, methods, input schemas, and response schemas — used by both client hooks and server routes for type safety

### Database
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Database**: PostgreSQL (required, uses `DATABASE_URL` environment variable)
- **Connection**: `node-postgres` (pg) Pool
- **Schema Push**: `drizzle-kit push` for applying schema changes (no migration files needed for development)
- **Tables**:
  - `users` — id, username, password (hashed), fullName, role (admin/user), createdAt
  - `categories` — id, name, description
  - `archives` — id, title, description, categoryId (FK), fileUrl, status (active/archived/trash), expiryDate, createdBy (FK), createdAt
  - `notifications` — id, userId (FK), message, isRead, createdAt
  - `audit_logs` — id, userId (FK), action, details, timestamp

### Storage Pattern
- `server/storage.ts` defines an `IStorage` interface and `DatabaseStorage` implementation
- This abstraction layer sits between routes and the database, making it easier to swap storage backends

### Dev vs Production
- **Development**: Vite dev server with HMR proxied through Express, `tsx` runs TypeScript directly
- **Production**: Vite builds static assets to `dist/public/`, esbuild bundles server to `dist/index.cjs`, Express serves static files with SPA fallback

## External Dependencies

### Required Services
- **PostgreSQL Database**: Required. Connection via `DATABASE_URL` environment variable. Provision a PostgreSQL database before running the app.

### Key npm Packages
- **drizzle-orm** + **drizzle-kit**: Database ORM and schema management
- **express** (v5): HTTP server framework
- **passport** + **passport-local**: Authentication
- **express-session**: Session management
- **@tanstack/react-query**: Client-side data fetching and caching
- **zod** + **drizzle-zod**: Runtime validation and type inference
- **recharts**: Dashboard charting
- **wouter**: Client-side routing
- **shadcn/ui** components (Radix UI primitives): Full UI component library
- **date-fns**: Date formatting

### Environment Variables
- `DATABASE_URL` — PostgreSQL connection string (required)
- `SESSION_SECRET` — Express session secret (defaults to hardcoded value if not set — change for production)

### Replit-Specific Plugins
- `@replit/vite-plugin-runtime-error-modal` — Runtime error overlay
- `@replit/vite-plugin-cartographer` — Dev tooling (dev only)
- `@replit/vite-plugin-dev-banner` — Dev banner (dev only)