# Architecture Assistant - Testing Strategy

## Overview

Estratégia de testes para garantir qualidade e confiabilidade do código.

---

## Ferramentas

| Tipo | Ferramenta | Uso |
|------|------------|-----|
| Unit | Vitest | Services, utils, hooks, components |
| Integration | Vitest + Supertest | API endpoints, queue processors |
| E2E | Playwright | Auth flow, core journeys |
| Component | Vitest + Testing Library | React components isolados |

---

## Cobertura Mínima

### Por Camada

| Camada | Cobertura | Foco |
|--------|-----------|------|
| `packages/shared` | 90%+ | Schemas, utils, types |
| `apps/api` services | 80%+ | Business logic |
| `apps/api` controllers | 60%+ | Request/response handling |
| `apps/web` hooks | 70%+ | Data fetching, state |
| `apps/web` components | 50%+ | Complex components only |

### O Que Testar

**SEMPRE testar**:
- Zod schemas (validação de input)
- Services com lógica de negócio
- Queue processors
- Hooks customizados
- Utilities compartilhadas

**NÃO testar** (baixo ROI):
- Componentes puramente visuais
- Wrappers simples de bibliotecas
- Configurações estáticas

---

## Estrutura de Testes

### Unit Tests (Co-located)

```
src/
├── services/
│   ├── meeting.service.ts
│   └── meeting.service.test.ts
├── utils/
│   ├── format.ts
│   └── format.test.ts
```

### Integration Tests

```
apps/api/
├── src/
│   └── modules/
│       └── meetings/
└── test/
    └── integration/
        └── meetings.integration.test.ts
```

### E2E Tests

```
apps/web/
├── src/
└── tests/
    └── e2e/
        ├── auth.spec.ts
        ├── meeting.spec.ts
        └── project.spec.ts
```

---

## Convenções

### Naming

```typescript
// Unit test
describe('MeetingService', () => {
  describe('summarizeMeeting', () => {
    it('should extract action items when valid transcript', () => {})
    it('should handle empty transcript gracefully', () => {})
  })
})

// E2E test
test.describe('Meeting Flow', () => {
  test('architect can start meeting session', async () => {})
  test('client can submit feedback on design', async () => {})
})
```

### Mocking

```typescript
// Mock Supabase
vi.mock('@/lib/supabase', () => ({
  supabase: {
    from: vi.fn().mockReturnValue({
      select: vi.fn().mockResolvedValue({ data: [], error: null })
    })
  }
}))

// Mock AI APIs
vi.mock('@anthropic-ai/sdk', () => ({
  Anthropic: vi.fn().mockImplementation(() => ({
    messages: {
      create: vi.fn().mockResolvedValue({ content: [{ text: 'summary' }] })
    }
  }))
}))
```

---

## CI/CD Integration

### GitHub Actions

```yaml
jobs:
  test:
    steps:
      - name: Unit Tests
        run: pnpm test --coverage

      - name: Integration Tests
        run: pnpm test:integration
        env:
          DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}

      - name: E2E Tests
        run: pnpm test:e2e
        env:
          BASE_URL: http://localhost:3000
```

### Pre-commit Hooks

```bash
# .husky/pre-commit
pnpm lint-staged
pnpm test --changed
```

---

## Métricas

### Goals

| Métrica | Target |
|---------|--------|
| Overall Coverage | > 70% |
| Critical Paths E2E | 100% |
| Test Duration (Unit) | < 30s |
| Test Duration (E2E) | < 5min |
| Flaky Rate | < 1% |
