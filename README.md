# Architecture Assistant

Plataforma SaaS de colaboração entre arquitetos e clientes, otimizando o processo de atendimento, apresentação de projetos, captura de feedback e acompanhamento de decisões com IA.

## O Problema

O processo de atendimento em arquitetura é altamente manual: plantas em papel, renders navegados por pastas em TV, anotações em agenda, referências do cliente via WhatsApp. Feedback verbal se perde, decisões não são rastreadas, e a comunicação pós-reunião é fragmentada.

## A Solução

Uma plataforma que digitaliza e otimiza cada etapa do atendimento arquitetônico:

- **Modo Reunião**: Apresentação otimizada + transcrição em tempo real + captura de feedback com IA
- **Portal do Cliente**: Revisão de plantas e renders em casa com ferramentas de feedback estruturado
- **IA Integrada**: Transcrição, sumarização, análise de referências visuais, geração de alternativas
- **Rastreabilidade Total**: Histórico de decisões, preferências e iterações do projeto

## Tech Stack

- **Frontend**: React 19, Vite 6, TypeScript 5.7, TanStack Query v5, Tailwind CSS v4, shadcn/ui
- **Backend**: NestJS 10.x (Fastify), BullMQ, Redis
- **Database**: Supabase (PostgreSQL 16, Auth, Storage)
- **AI**: Claude (sumarização/visão), Deepgram (transcrição PT), FLUX.2 (geração de imagens)
- **Monorepo**: pnpm workspaces

## Estrutura

```
apps/
  web/        # App cliente (React) - Arquitetos & Clientes
  admin/      # Painel admin (React)
  api/        # Backend NestJS
packages/
  shared/     # Zod schemas, tipos, DTOs
  ui/         # Design System (@archassist/ui)
  observability/ # Logs, tracing, errors
specs/        # Feature specifications (Spec-Driven Development)
supabase/     # Migrations, Edge Functions
```

## Setup

```bash
pnpm install
pnpm dev
```

## Development

Este projeto segue **Spec-Driven Development**. Toda feature começa com specs antes de código:

1. `/speckit.specify` - Criar requisitos
2. `/speckit.clarify` - Esclarecer ambiguidades
3. `/speckit.plan` - Plano técnico
4. `/speckit.tasks` - Tarefas acionáveis
5. `/speckit.analyze` - Validar consistência
6. `/speckit.implement` - Escrever código

Ver [CLAUDE.md](./CLAUDE.md) para guidelines completas e [CONTRIBUTING.md](./CONTRIBUTING.md) para guia de contribuição.
