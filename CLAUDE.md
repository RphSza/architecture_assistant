# Architecture Assistant - Development Guidelines

## Overview

SaaS com **Arquitetura Híbrida**: Frontend React comunica direto com Supabase (RLS), Backend NestJS para lógica complexa, IA e filas.

**Propósito**: Plataforma de colaboração entre arquitetos e clientes, otimizando o processo de atendimento, apresentação de projetos, captura de feedback e acompanhamento de decisões com IA.

---

## Filosofia Core

### Princípios Inegociáveis

1. **Spec-Driven Development**: Toda feature começa com specs em `/specs/` antes de código
2. **AI como Co-Piloto**: AI agents fazem 70% do trabalho pesado
3. **Zero Complexidade Desnecessária**: Se não resolve problema real, não entra
4. **Observabilidade Embutida**: Logs/métricas são cidadãos de primeira classe, não afterthought

### Pipeline Spec Kit (Obrigatório)

Siga esta ordem exata. Argumentos extras após o comando guiam a IA.

| Passo | Comando | O que faz |
|-------|---------|-----------|
| 1 | `/speckit.specify` | Cria requisitos (user stories, regras de negócio) |
| 2 | `/speckit.clarify` | **Obrigatório** - IA pergunta sobre áreas vagas |
| 3 | `/speckit.plan` | Gera plano técnico (arquivos a criar/editar) |
| 4 | `/speckit.tasks` | Quebra em tarefas acionáveis (tasks.md) |
| 5 | `/speckit.analyze` | Valida consistência e segurança |
| 6 | `/speckit.implement` | Escreve o código |

> **Regra 80/20**: `/speckit.implement` entrega a estrutura (80%). Os 20% finais (refinamento) são via chat ou código manual. Volte ao `/specify` apenas para mudanças estruturais.

### Constitution (`/speckit.constitution`)

Define os princípios globais do projeto em `.specify/memory/constitution.md`. **Apenas Tech Leads** devem alterar - mudanças afetam todos os specs futuros.

---

## Nomenclatura de Specs

**Padrão Obrigatório:** `AAAAMMDD-nome-da-feature/`

- Correto: `20260227-meeting-transcription/`
- Errado: `007-meeting-transcription/` (numeração sequencial)

**Motivo**: Evita colisão de arquivos entre múltiplos desenvolvedores.

---

## Tech Stack

### Frontend (apps/web, apps/admin)
```typescript
// Core
React 19              // Concurrent features + Server Components ready
Vite 6                // Build instantâneo + HMR perfeito
TypeScript 5.7        // Type-safe end-to-end

// State & Data
TanStack Query v5     // Server state + cache automático
Zustand               // Client state (minimal)
TanStack Router       // Type-safe routing + code-splitting

// UI/Styling
Tailwind CSS v4       // Utility-first + JIT
shadcn/ui             // Componentes acessíveis + customizáveis
Lucide React          // Ícones consistentes

// Forms & Validation
React Hook Form       // Performance + DX
Zod                   // Schema validation compartilhado
```

### Backend (apps/api)
```typescript
// Framework
NestJS 10.x           // Arquitetura escalável + DI nativo
Fastify Adapter       // 2x mais rápido que Express

// Queues & Jobs
BullMQ                // Filas robustas + Redis
@bull-board/nestjs    // Dashboard visual (dev/staging)

// Observability
Pino                  // Logs estruturados (JSON)
@opentelemetry/sdk    // Tracing distribuído
@sentry/nestjs        // Error tracking + Performance

// Validation & HTTP
Zod                   // DTOs type-safe
Axios                 // HTTP client com interceptors

// AI Integration
@anthropic-ai/sdk     // Claude API (meeting summarization, image analysis)
deepgram-sdk          // Real-time transcription (Portuguese)
```

### Dados & Infra
```yaml
Database: Supabase PostgreSQL 16
  - RLS (Row Level Security) no frontend
  - Connection Pooler (PgBouncer)
  - Índices otimizados (EXPLAIN ANALYZE)

Auth: Supabase Auth
  - JWT + Refresh tokens
  - MFA ready

Storage: Supabase Storage
  - CDN embutido
  - Transformações de imagem

Cache & Queues: Redis 7.x
  - BullMQ (filas)
  - Cache de queries (opcional)

Observability: Sentry + Axiom/BetterStack
  - Logs estruturados
  - APM + Tracing
  - Uptime monitoring
```

### DevOps & Tooling
```yaml
Monorepo: pnpm workspaces
Docker: Compose (dev) + Fly.io/Railway (prod)
CI/CD: GitHub Actions
  - Lint + Type-check
  - Tests (Vitest + Playwright)
  - Deploy automático

Secrets: Doppler ou Infisical
Feature Flags: PostHog (analytics + flags)
```

---

## Project Structure

```text
architecture-assistant/
├── .cursorrules                    # Regras globais (spec coding)
├── .claude/
│   └── commands/                   # Comandos SpecKit
│
├── specs/                          # SPECS CENTRALIZADAS
│   ├── AAAAMMDD-feature-name/      # Pasta por feature (data + nome)
│   │   ├── spec.md                 # Requisitos
│   │   ├── plan.md                 # Plano técnico
│   │   ├── tasks.md                # Tarefas
│   │   ├── contracts/              # Tipos, schemas
│   │   └── checklists/             # QA checklist
│   ├── architecture.md             # Decisões arquiteturais
│   ├── testing-strategy.md         # Cobertura + ferramentas
│   ├── security-checklist.md       # OWASP + compliance
│   └── LessonsLearned.md           # Feedback loop para AI
│
├── apps/
│   ├── web/                        # App cliente (React)
│   │   ├── .cursorrules            # Regras específicas do web
│   │   ├── src/
│   │   │   ├── features/           # Feature-based (não pages/)
│   │   │   ├── components/         # Shared UI
│   │   │   ├── lib/                # Supabase, query-client, observability
│   │   │   └── routes/             # TanStack Router
│   │   └── tests/                  # unit/ + e2e/
│   │
│   ├── admin/                      # Dashboard admin (React)
│   │   └── (estrutura similar)
│   │
│   └── api/                        # Backend NestJS
│       ├── .cursorrules
│       ├── src/
│       │   ├── modules/            # Feature modules
│       │   ├── common/             # Filters, interceptors, guards
│       │   └── app.module.ts
│       └── test/                   # unit/ + integration/ + e2e/
│
├── packages/
│   ├── shared/                     # Código compartilhado
│   │   └── src/
│   │       ├── schemas/            # Zod schemas
│   │       ├── types/              # TypeScript types
│   │       ├── constants/
│   │       └── utils/
│   │
│   ├── ui/                         # Design System (@archassist/ui)
│   │   └── src/
│   │       ├── components/
│   │       ├── lib/
│   │       └── styles/
│   │
│   └── observability/              # Logs + Tracing + Errors
│       └── src/
│           ├── logger.ts           # Pino wrapper
│           ├── tracer.ts           # OpenTelemetry
│           └── sentry.ts           # Sentry config
│
├── supabase/                       # SOMENTE LEITURA para AI
│   ├── config.toml
│   ├── schema_snapshot.sql
│   ├── migrations/
│   ├── functions/
│   └── seed/
│
└── docs/
    ├── architecture/
    ├── api/
    ├── runbooks/
    └── onboarding.md
```

---

## Commands

```bash
# Instalação
pnpm install          # Instalar deps

# Desenvolvimento
pnpm dev              # Dev server (todos os apps)
pnpm dev:web          # Apenas web
pnpm dev:admin        # Apenas admin
pnpm dev:api          # Apenas API

# Build & Test
pnpm build            # Build produção
pnpm test             # Unit tests (Vitest)
pnpm test:e2e         # E2E tests (Playwright)
pnpm lint             # Linting
pnpm type-check       # TypeScript check

# Database
pnpm db:types         # Generate Supabase types (seguro)

# Docs
pnpm docs:api         # Generate OpenAPI docs
```

---

## Key Rules

### Architecture Constraints

1. **Frontend → Supabase**: CRUD direto via RLS
2. **Frontend → API**: Apenas para lógica complexa (AI, payments, queues)
3. **Shared Code**: Sempre em `packages/shared` (schemas, types, utils)
4. **No Circular Dependencies**: Entre apps

### Code Generation Guidelines

1. **Antes de gerar código**:
   - Ler spec relevante em `/specs/`
   - Verificar `/specs/LessonsLearned.md` para erros passados
   - Checar contratos de API em `/specs/` contracts
   - **OBRIGATÓRIO**: Antes de escrever queries Supabase, SEMPRE verificar `supabase/schema_snapshot.sql`

2. **Ao criar features**:
   - Gerar Zod schema em `packages/shared/schemas` primeiro
   - Adicionar logging estruturado (`@archassist/observability`)
   - Incluir error handling com contexto Sentry
   - Escrever testes junto com implementação

3. **File naming**:
   - Components: `PascalCase.tsx`
   - Utils/services: `kebab-case.ts`
   - Tests: `*.test.ts` (co-located)

4. **Proibido**:
   - `any` type (usar `unknown` + validation)
   - `console.log` (usar structured logger)
   - Secrets hardcoded (usar env vars)
   - Queries diretas no frontend (usar Supabase client)

### Testing Requirements

- **Unit**: Services, utils, complex components
- **Integration**: API endpoints, queue processors
- **E2E**: Auth flow, core user journeys

### Observability Requirements

- **Logs**: Pino com contexto (userId, traceId, feature)
- **Errors**: try/catch com Sentry breadcrumbs
- **Metrics**: Queue job duration, API latency
- **Traces**: OpenTelemetry para cross-service

### Boas Práticas de Commit (Spec-Código)

1. **Um commit = Um Spec**: Nunca misture specs diferentes no mesmo commit
2. **Commit completo**: Deve conter o spec (`.md`) + todos os arquivos de código relacionados
3. **Mensagem exemplo**: `feat: implementa transcrição de reuniões (spec 20260227)`

### Supabase - Regras para AI

**IMPORTANTE: AI agents NÃO executam alterações no banco de produção.**

#### O que AI PODE fazer

**Via arquivos locais:**
- Ler `supabase/schema_snapshot.sql` para entender estrutura do banco
- Sugerir migrations em `supabase/migrations/`
- Criar/otimizar Edge Functions em `supabase/functions/`
- Analisar RLS policies e sugerir melhorias
- Gerar types com `pnpm db:types`

#### O que AI NÃO PODE fazer
- Executar qualquer operação de escrita no banco
- Executar `supabase db push` ou qualquer comando que altere banco remoto
- Rodar migrations automaticamente

**Workflow de migrations:**
1. AI sugere SQL em `supabase/migrations/YYYYMMDDHHMMSS_descricao.sql`
2. Humano revisa o SQL
3. Humano executa manualmente no Supabase Dashboard (SQL Editor)
4. Humano atualiza `schema_snapshot.sql` se necessário

### When Errors Occur

1. Logar detalhes em `/specs/LessonsLearned.md`
2. Incluir: mensagem de erro, root cause, fix aplicado
3. Atualizar spec relevante se requisitos estavam unclear

---

## Quick Reference

### Criar Nova Feature

1. Criar pasta `/specs/AAAAMMDD-nome-da-feature/`
2. Rodar `/speckit.specify` com descrição da feature
3. Rodar `/speckit.clarify` e responder com atenção
4. Rodar `/speckit.plan` → `/speckit.tasks` → `/speckit.analyze`
5. Rodar `/speckit.implement`
6. Refinar via chat ou código manual (20% restantes)
7. Commitar spec + código juntos
8. Atualizar `LessonsLearned.md` se houver problemas

### Links Úteis

- Specs: `/specs/`
- Design System: `/packages/ui/`
- Shared Schemas: `/packages/shared/src/schemas/`
- API Modules: `/apps/api/src/modules/`
- Constitution: `.specify/memory/constitution.md`
