# Guia de Contribuição - Architecture Assistant

## Pré-requisitos

- Node.js 20+
- pnpm 9+
- Git

## Setup

```bash
# Clone o repositório
git clone <repo-url>
cd architecture-assistant

# Instale dependências
pnpm install

# Inicie o ambiente de dev
pnpm dev
```

## Estrutura do Projeto

```
architecture-assistant/
├── apps/
│   ├── admin/          # Dashboard administrativo (React)
│   ├── api/            # Backend NestJS
│   └── web/            # App cliente (React)
├── packages/
│   ├── shared/         # Schemas Zod e types compartilhados
│   ├── ui/             # Design System (@archassist/ui)
│   └── observability/  # Logs, tracing, errors
├── specs/              # Specs de features
└── supabase/           # Edge Functions e migrations
```

## Workflow de Desenvolvimento

### 1. Spec First

Toda feature começa com uma spec em `/specs/`:

```markdown
# Feature: Nome da Feature

## User Story
Como [persona], quero [objetivo] para [benefício].

## Acceptance Criteria
- [ ] Critério 1
- [ ] Critério 2

## API Contract
...
```

### 2. Branch Naming

```
feature/nome-da-feature
fix/descricao-do-bug
refactor/area-refatorada
```

### 3. Commit Messages

Usamos conventional commits:

```
feat(admin): add meeting transcription page
fix(api): handle null workspace gracefully
refactor(ui): extract Button variants
docs: update README
```

### 4. Pull Requests

- Descreva o que foi feito
- Link para a spec/issue relacionada
- Screenshots se houver mudanças visuais
- Marque reviewers

## Padrões de Código

### TypeScript

- Nunca use `any`, prefira `unknown` com validação
- Zod schemas em `packages/shared/schemas/`
- Types derivados dos schemas quando possível

### React

- Componentes funcionais com TypeScript
- Hooks customizados para lógica reutilizável
- TanStack Query para data fetching
- Sonner para toasts

### Styling

- Tailwind CSS v4 com `@theme`
- shadcn/ui como base
- `cn()` para merge de classes

### Nomenclatura

- Components: `PascalCase.tsx`
- Hooks: `useCamelCase.ts`
- Utils: `kebab-case.ts`
- Tests: `*.test.ts` (co-located)

## Testes

```bash
# Unit tests
pnpm test

# E2E tests
pnpm test:e2e

# Type check
pnpm type-check
```

## Recursos

- [CLAUDE.md](./CLAUDE.md) - Instruções para AI agents
- [specs/LessonsLearned.md](./specs/LessonsLearned.md) - Erros e soluções
