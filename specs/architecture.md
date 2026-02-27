# Architecture Assistant - Architecture Decisions

## Overview

Este documento registra as decisões arquiteturais (ADRs) do projeto Architecture Assistant.

---

## ADR-001: Arquitetura Híbrida (Frontend + BaaS + Backend)

### Contexto
Precisamos de uma arquitetura que permita desenvolvimento rápido sem sacrificar escalabilidade, especialmente para integrações de IA.

### Decisão
Adotar arquitetura híbrida:
- **Frontend → Supabase**: CRUD direto via RLS para operações simples
- **Frontend → Backend**: Para lógica complexa (AI, payments, queues, real-time)

### Consequências
- (+) Menor latência para operações CRUD
- (+) Menos código no backend
- (+) RLS garante segurança no nível do banco
- (-) Lógica de negócio distribuída
- (-) Necessidade de manter RLS policies atualizadas

---

## ADR-002: Monorepo com pnpm Workspaces

### Contexto
Múltiplos apps (web, admin, api) compartilham código (schemas, types).

### Decisão
Usar pnpm workspaces com estrutura:
```
apps/      # Aplicações deployáveis
packages/  # Código compartilhado
```

### Consequências
- (+) Compartilhamento de código type-safe
- (+) Versionamento único
- (+) CI/CD simplificado
- (-) Build mais complexo
- (-) Curva de aprendizado

---

## ADR-003: Tailwind CSS v4 com @theme

### Contexto
Design System precisa de tokens customizáveis e performance.

### Decisão
Usar Tailwind CSS v4 com:
- `@theme` directive para tokens CSS
- shadcn/ui como base de componentes
- Package `@archassist/ui` compartilhado

### Consequências
- (+) CSS-first configuration
- (+) Menor bundle size
- (+) Tokens como CSS custom properties
- (-) Breaking changes do Tailwind v3

---

## ADR-004: Observabilidade como Cidadão de Primeira Classe

### Contexto
Debugging em produção é crítico para SaaS com integrações de IA.

### Decisão
Implementar desde o início:
- **Logs**: Pino (estruturados, JSON)
- **Errors**: Sentry (tracking + performance)
- **Traces**: OpenTelemetry (cross-service)

Package compartilhado: `@archassist/observability`

### Consequências
- (+) MTTR reduzido drasticamente
- (+) Visibilidade de ponta a ponta
- (-) Overhead inicial de setup
- (-) Custo de serviços externos

---

## ADR-005: BullMQ para Processamento Assíncrono

### Contexto
Operações longas (AI transcription, render generation, summarization) não podem bloquear requests.

### Decisão
Usar BullMQ + Redis para:
- Jobs > 2 segundos
- Retries com backoff exponencial
- Bull Board para monitoramento

### Consequências
- (+) UX responsiva
- (+) Retry automático
- (+) Visibilidade de filas
- (-) Complexidade adicional
- (-) Redis como dependência

---

## ADR-006: Spec-Driven Development

### Contexto
AI agents precisam de contexto claro para gerar código de qualidade.

### Decisão
Toda feature deve ter spec em `/specs/` antes do código:
- User Story
- Acceptance Criteria
- API Contract
- Database Schema
- Security Requirements
- Observability Requirements

### Consequências
- (+) Código gerado com menos bugs
- (+) Documentação sempre atualizada
- (+) Onboarding facilitado
- (-) Overhead inicial por feature
- (-) Manutenção de specs

---

## ADR-007: AI Stack (Claude + Deepgram + FLUX.2)

### Contexto
A plataforma precisa de múltiplas capacidades de IA: transcrição de reuniões em português, sumarização inteligente, análise de imagens de referência, geração de visualizações.

### Decisão
- **Transcrição em tempo real**: Deepgram Nova-3 (melhor WER para português, streaming nativo)
- **Sumarização/Análise**: Claude Opus/Sonnet (1M context window, excelente em português)
- **Análise de imagens**: Claude Vision (extração de estilo, paleta de cores)
- **Geração de imagens**: FLUX.2 via API (melhor qualidade para arquitetura)
- **Geração 3D**: Tripo API (topologia limpa para arquitetura)
- **Style matching**: CLIP embeddings + Vector DB

### Consequências
- (+) Best-in-class para cada tarefa
- (+) APIs estáveis e documentadas
- (+) Custos previsíveis por uso
- (-) Múltiplos vendors para gerenciar
- (-) Custo variável baseado em uso

---

## ADR-008: WebXR para VR Walkthroughs (Futuro)

### Contexto
Walkthrough em VR agrega valor para apresentação de projetos a clientes.

### Decisão
Quando implementado, usar:
- Three.js + WebXR API
- Exportar modelos para glTF/GLB
- Progressive enhancement: Desktop 3D → VR headset → AR celular

### Consequências
- (+) Multiplataforma (Meta Quest, Vision Pro, browser)
- (+) Sem app store submission
- (+) URL-based sharing
- (-) Performance desafiante para modelos complexos
- (-) Adoção de VR ainda limitada

---

## Decision Log

| ID | Decisão | Data | Status |
|----|---------|------|--------|
| ADR-001 | Arquitetura Híbrida | 2026-02 | Accepted |
| ADR-002 | Monorepo pnpm | 2026-02 | Accepted |
| ADR-003 | Tailwind CSS v4 | 2026-02 | Accepted |
| ADR-004 | Observabilidade | 2026-02 | Accepted |
| ADR-005 | BullMQ | 2026-02 | Accepted |
| ADR-006 | Spec-Driven | 2026-02 | Accepted |
| ADR-007 | AI Stack | 2026-02 | Accepted |
| ADR-008 | WebXR/VR | 2026-02 | Proposed |
