# Architecture Assistant SaaS Constitution

## Core Principles

### I. Hybrid Architecture

Frontend applications (React) MUST communicate directly with Supabase for standard CRUD operations using Row Level Security (RLS). The NestJS backend MUST only handle:
- Complex business logic orchestration
- AI processing and integration (transcription, summarization, image analysis)
- Payment processing workflows
- Queue management and background tasks
- Real-time meeting features (WebSocket/WebRTC)

**Rationale**: Direct frontend-to-Supabase communication reduces latency and simplifies the stack. Backend involvement is reserved for operations requiring server-side security, secrets, or long-running processes.

### II. Type Safety First

All database types MUST be auto-generated via `supabase gen types`. Manual type definitions for database entities are PROHIBITED. Import types from `Database['public']['Tables']`. Zod schemas in `packages/shared` MUST be used for all form validation across frontend and backend.

**Rationale**: Auto-generated types eliminate drift between database schema and application code. Shared Zod schemas ensure consistent validation rules across the entire stack.

### III. Queue-Driven Background Processing

Any operation exceeding 2 seconds MUST be delegated to BullMQ. Each task type requires a dedicated `.processor.ts` file. The Bull-Board dashboard MUST be accessible at `/admin/queues` with appropriate protection.

**Rationale**: Long-running operations block HTTP connections and degrade user experience. Queue-based processing enables retry logic, monitoring, and horizontal scaling of background work. This is especially critical for AI operations (transcription, render generation, 3D model generation).

### IV. No Parallel Authentication Systems

NestJS MUST validate JWTs issued by Supabase Auth using Guards. Creating a separate authentication system or user store is PROHIBITED. All user identity and session management flows through Supabase Auth.

**Rationale**: Multiple auth systems create security vulnerabilities and inconsistent user states. A single source of truth for authentication simplifies debugging and reduces attack surface.

### V. AI-First Design

Every feature SHOULD evaluate if AI can enhance the user experience. AI integrations MUST:
- Use queue-based processing for operations > 2 seconds
- Provide graceful fallback when AI services are unavailable
- Log all AI interactions for quality improvement
- Never expose raw AI outputs without human review option

**Rationale**: The platform's core value proposition is AI-enhanced architecture collaboration. AI must be reliable, observable, and always offer human override.

### VI. Separation of Concerns

UI components MUST be presentational ("dumb"). Data fetching and mutation logic MUST reside in custom hooks using TanStack Query (e.g., `useMeetings`, `useProjectFeedback`). Client-side state (non-server) uses Zustand.

**Rationale**: Separating data logic from presentation improves testability, reusability, and makes components easier to reason about. TanStack Query handles caching, refetching, and optimistic updates consistently.

## Technology Stack Constraints

### Frontend Requirements (apps/web, apps/admin)
- **Core**: React 19, Vite 6, TypeScript 5.x
- **Server State**: TanStack Query v5
- **Client State**: Zustand
- **Routing**: TanStack Router (type-safe)
- **UI**: Tailwind CSS v4, shadcn/ui components, Lucide React icons
- **Forms**: React Hook Form + Zod validation

### Backend Requirements (apps/api)
- **Framework**: NestJS 10.x with Fastify adapter
- **Queues**: BullMQ with Redis, @bull-board/nestjs for monitoring
- **Validation**: Zod via shared DTOs
- **AI**: Anthropic SDK (Claude), Deepgram SDK (transcription)

### Infrastructure Requirements
- **Database**: Supabase (PostgreSQL 16)
- **Auth**: Supabase Auth (JWT)
- **Storage**: Supabase Storage
- **Local Dev**: Docker Compose for Redis (required), Supabase local (optional)

### Monorepo Structure
```text
architecture-assistant/
├── apps/
│   ├── web/          # Customer-facing app (React) - Architects & Clients
│   ├── admin/        # Admin panel (React)
│   └── api/          # Backend (NestJS)
├── packages/
│   ├── shared/       # Zod schemas, types, DTOs
│   ├── ui/           # Design System (@archassist/ui)
│   └── observability/ # Logs, tracing, errors
└── supabase/         # Migrations, config
```

## Development Workflow

### Before Implementation
0. Create spec folder using format `AAAAMMDD-feature-name/` (date + descriptive name)
1. Read relevant existing code and understand patterns
2. Verify proposed changes align with Constitution principles
3. Check if operation requires backend or can use direct Supabase access

### During Implementation
1. Generate database types before writing data-related code
2. Create Zod schemas in `packages/shared` before implementing forms
3. Use custom hooks for all data operations
4. Delegate operations >2 seconds to BullMQ queues

## Governance

This Constitution establishes non-negotiable architectural constraints for the Architecture Assistant project. All code contributions MUST verify compliance with these principles.

**Amendment Process**:
1. Proposed changes MUST be documented with rationale
2. Changes require explicit approval
3. Version number MUST be updated following semver
4. All dependent templates MUST be reviewed for consistency after amendments

**Compliance Review**:
- Pull requests MUST include self-assessment against Constitution principles
- Architecture decisions deviating from Constitution require explicit justification in Complexity Tracking

**Version**: 1.0.0 | **Ratified**: 2026-02-27 | **Last Amended**: 2026-02-27
