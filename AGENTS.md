# Architecture Assistant - Development Guidelines

## Overview

SaaS com **Arquitetura Híbrida**: Frontend React comunica direto com Supabase (RLS), Backend NestJS para lógica complexa, IA e filas.

**Propósito**: Plataforma de colaboração entre arquitetos e clientes para otimizar o processo de atendimento em arquitetura.

## Tech Stack

### Frontend (apps/web, apps/admin)
- React 19, Vite 6, TypeScript 5.x
- TanStack Query v5 + Zustand
- TanStack Router (type-safe)
- Tailwind CSS v4 + shadcn/ui

### Backend (apps/api)
- NestJS 10.x (Fastify)
- BullMQ (Redis) + Bull-Board
- Zod validation

### Infra
- Supabase (Postgres 16, Auth, Storage)
- pnpm workspaces (monorepo)
- Docker Compose (Redis local)

## Project Structure

```text
apps/
  web/        # App cliente (React)
  admin/      # Painel admin (React)
  api/        # Backend NestJS
packages/
  shared/     # Zod schemas, tipos, DTOs
  ui/         # Design System (@archassist/ui)
  observability/ # Logs, tracing, errors
supabase/     # Migrations, config
```

## Commands

```bash
pnpm install          # Instalar deps
pnpm dev              # Dev server (todos os apps)
pnpm build            # Build produção
pnpm test             # Testes
pnpm lint             # Linting
```

## Key Rules

1. **Tipos do DB:** Sempre usar `supabase gen types`, nunca criar tipos manuais
2. **Filas:** Processamento > 5s vai pro BullMQ
3. **Validação:** Usar Zod schemas de `packages/shared`
4. **Componentes:** UI "burra", lógica em custom hooks com TanStack Query
