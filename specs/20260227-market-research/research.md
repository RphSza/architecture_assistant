# Pesquisa de Mercado e Análise de Viabilidade - Architecture Assistant

**Data**: 2026-02-27
**Status**: Completa

---

## 1. Contexto: O Problema

A experiência típica de atendimento arquiteto-cliente hoje é:

1. **Reunião presencial**: Arquiteto abre planta em papel (~40x70cm) na mesa
2. **Visualizações em TV**: Imagens renderizadas navegadas via pastas no servidor
3. **Captura de feedback**: Anotações em agenda física (parciais, perdem nuances)
4. **Referências do cliente**: Mostradas no celular, sem registro estruturado
5. **Pós-reunião**: Envio de materiais por WhatsApp para revisão em casa
6. **Comunicação de mudanças**: Volta por WhatsApp, sem rastreabilidade

**Problemas identificados**:
- Feedback verbal se perde (velocidade da conversa > capacidade de anotação)
- Imagens de referência do cliente ficam desconectadas do projeto
- Não há histórico estruturado de decisões
- Comunicação pós-reunião fragmentada (WhatsApp)
- Cliente revisa em casa sem ferramentas adequadas
- Arquiteto não tem visibilidade do que o cliente revisou ou decidiu

---

## 2. Plataformas Existentes

### 2.1 Brasil

| Plataforma | Foco | Portal Cliente | Meeting Tools | Feedback | Preço |
|------------|------|---------------|---------------|----------|-------|
| **Vobi** | Gestão de obra | Básico | Não | Não | N/D |
| **Veja Obra** | Monitoramento | Não | Não | Não | N/D |
| **Sienge** | ERP construção | Não | Não | Não | Enterprise |
| **ConstruConnect** | Marketplace | Não | Não | Não | N/D |

**Gap no Brasil**: Todas focam em gestão de obra/financeiro. Nenhuma aborda a fase de design/atendimento/apresentação.

### 2.2 Internacional

| Plataforma | País | 3D/Viz | Portal | Feedback | Mood Board | Preço |
|------------|------|--------|--------|----------|------------|-------|
| **Houzz Pro** | US | Básico | Sim | Não | Sim | $249-399/mês |
| **Programa** | US | Não | Forte | Aprovações | Sim | $47-59/mês |
| **Mydoma** | Canadá | Add-on | Sim | Básico | Sim | $64+/mês |
| **DesignFiles** | US | Básico | Sim | Comentários | Forte | $49-69/mês |
| **Foyr Neo** | US/India | Forte | Básico | Não | Não | $29-99/mês |
| **Cedreo** | França | Forte | Não | Não | Não | N/D |
| **Morpholio** | US | Sketch/LiDAR | Não | Não | Forte | $8-20/mês |
| **Milanote** | Austrália | Não | Não | Comentários | Sim | Free-$50/mês |

### 2.3 VR/AR para Arquitetura

| Plataforma | Tipo | Client Facing | Feedback | Preço |
|------------|------|---------------|----------|-------|
| **SENTIO VR** | VR Quest | Sim | Não | Flexível |
| **Enscape** | RT Render + VR | View-only | Não | ~$480/ano |
| **Twinmotion** | RT Render | Cloud share | Não | Flexível |
| **Lumion** | Render | Não | Não | $1500+/ano |

---

## 3. GAPs Críticos - Oportunidade de Mercado

### Gap 1: Experiência Unificada de Reunião
Nenhuma ferramenta oferece interface otimizada para:
- Exibir plantas e renders em tela grande durante reunião
- Permitir anotação ao vivo pelo arquiteto enquanto discute
- Capturar feedback verbal do cliente em tempo real, vinculado a elementos do design

### Gap 2: Integração de Imagens de Referência do Cliente
Nenhuma ferramenta permite:
- Cliente compartilhar imagens do celular durante reunião de forma seamless
- Imagens vinculadas automaticamente ao cômodo/elemento sendo discutido
- Eliminar fricção do "me manda por WhatsApp"

### Gap 3: Continuidade Reunião → Pós-Reunião
Nenhuma ferramenta cria ponte estruturada entre:
- O que foi discutido na reunião (decisões, preferências, feedback)
- O que o cliente revisa em casa depois
- Como o cliente comunica mudanças de volta ao arquiteto

### Gap 4: Feedback Estruturado em Projetos de Arquitetura
Ferramentas de feedback existentes (Filestage, Marker.io) são para design gráfico/web. Nenhuma é projetada para:
- Anotação de planta por clientes não-técnicos
- Captura de preferências por cômodo
- Vinculação de imagens de referência a decisões de design

### Gap 5: Localização para o Mercado Brasileiro
Ferramentas internacionais são:
- Precificadas em USD (desfavorável para BR)
- Não localizadas em português
- Não integradas ao WhatsApp (canal dominante no Brasil)
- Sem integrações com fornecedores/catálogos brasileiros

### Gap 6: IA no Workflow de Reunião
Nenhuma ferramenta oferece:
- Transcrição automática de reunião com extração de decisões
- Interpretação de imagens de referência por IA ("o cliente gosta desse estilo porque...")
- Geração de alternativas de design baseadas em preferências capturadas

---

## 4. Stack de IA Recomendada

### 4.1 Transcrição de Reunião em Português

| Modelo | WER (PT) | Real-time | API | Custo | Recomendação |
|--------|----------|-----------|-----|-------|-------------|
| **Deepgram Nova-3** | 7-16% | Sim (WebSocket) | Completa | Por minuto | **Principal** |
| Whisper Large-v3 | 8-15% | Não (chunking) | Self-host | GPU only | Fallback/batch |
| AssemblyAI Universal-2 | ~14.5% | Sim | Completa | Por minuto | Alternativa |
| Google Speech | Variável | Sim | Completa | Por minuto | Se já usar GCP |

**Decisão**: Deepgram Nova-3 como principal (melhor WER em produção para PT, streaming nativo, code-switching).

### 4.2 Sumarização e Extração de Ações

| Modelo | Context Window | Qualidade PT | API | Custo |
|--------|---------------|-------------|-----|-------|
| **Claude Opus 4.5/4.6** | 1M tokens | Excelente | Sim | $5/$25 por MTok |
| GPT-4o/4.1 | 128K tokens | Bom | Sim | Competitivo |

**Decisão**: Claude Opus para sumarização (1M context = reuniões inteiras; excelente em português; structured output).

**Schema de extração**:
- Decisões-chave (materiais, layout, estilo)
- Preferências do cliente (cores, texturas, mobiliário)
- Itens de ação (com responsável, prazo, prioridade)
- Referências discutidas (vinculadas a imagens)
- Discussões de orçamento

### 4.3 Análise de Imagens de Referência

| Modelo | Uso | API | Custo |
|--------|-----|-----|-------|
| **Claude Vision** | Extração detalhada de estilo | Sim | Token-based |
| GPT-4o Vision | Análise multimodal | Sim | Token-based |
| **CLIP** | Similarity matching | Open-source | Self-host |

**Decisão**: Claude Vision para análise detalhada (paleta de cores, materiais, era de design, mood). CLIP para matching de similaridade em banco vetorial.

**Pipeline**:
```
[Imagem de referência] → [Claude Vision] → [Perfil de estilo estruturado (JSON)]
                       → [CLIP embedding] → [Vector DB] → [Designs similares]
```

### 4.4 Geração de Visualizações

| Modelo | Qualidade Arquitetura | API | Custo |
|--------|----------------------|-----|-------|
| **FLUX.2** | Excelente (física real) | Sim | $0.01-0.05/img |
| SDXL + ControlNet | Bom (condicionado) | Sim/self-host | $0.01-0.03/img |
| Midjourney V7 | Melhor estética | **Sem API oficial** | $10-120/mês |
| GPT-4o Images | Bom + texto | Sim | Token-based |

**Decisão**: FLUX.2 via API como principal (melhor qualidade para arquitetura, API disponível). SDXL + ControlNet para geração condicionada (sketch-to-render, floor-plan-to-viz).

### 4.5 Geração 3D

| Modelo | Topologia | API | Custo |
|--------|-----------|-----|-------|
| **Tripo API** | Limpa (quad) | Sim (REST) | ~$20/mês |
| Meshy AI | PBR textures | Sim | ~$20/mês |

**Decisão**: Tripo API para modelos arquitetônicos (topologia limpa). Meshy para assets com PBR (VR walkthroughs).

### 4.6 Style Matching

**Abordagem**: CLIP embeddings + Vector DB (Pinecone/pgvector)
- Encode imagens de referência com CLIP
- Armazenar embeddings em vector DB
- Query: "encontre designs similares a esta referência" = nearest-neighbor search
- Complementar com perfil de estilo do Claude Vision

---

## 5. Realidade Virtual - Avaliação

### Estado Atual (2026)

| Plataforma | Market Share | Preço | WebXR |
|-----------|-------------|-------|-------|
| Meta Quest 3 | 74.6% | ~$500 | Sim (90Hz) |
| Apple Vision Pro | Nicho | ~$3,500 | Sim (limitado) |

### Viabilidade para o Produto

**Tecnologia**: Three.js + WebXR API
- Multiplataforma (Quest, Vision Pro, browser desktop)
- Sem app store submission (URL-based)
- Progressive enhancement: Desktop 3D → VR headset → AR celular

**Recomendação**: Implementar como feature premium/futura (Phase 2+)
- **MVP**: Viewer 3D no browser com navegação first-person
- **V2**: VR walkthrough via WebXR (Quest 3 target)
- **V3**: AR overlay no celular (visualizar móvel no espaço real)

**Justificativa para postergar**:
- Adoção de VR ainda limitada entre clientes de arquitetura residencial
- Complexidade do pipeline 3D (conversão de modelos)
- Foco inicial deve ser no gap mais crítico: captura de feedback + comunicação

---

## 6. Proposta de Funcionalidades do SaaS

### 6.1 Core (MVP)

1. **Modo Reunião (Meeting Mode)**
   - Apresentação de plantas e renders em tela grande/TV
   - Navegação otimizada para apresentação (swipe, zoom, fullscreen)
   - Timer de reunião com agenda

2. **Captura Inteligente de Feedback**
   - Transcrição em tempo real (Deepgram Nova-3)
   - Sumarização automática com extração de decisões (Claude)
   - Anotações manuais do arquiteto vinculadas a elementos

3. **Referências do Cliente**
   - QR Code para cliente enviar imagens do celular direto para a sessão
   - Upload instantâneo sem necessidade de app
   - IA analisa e categoriza automaticamente (Claude Vision)
   - Vinculação a cômodo/elemento sendo discutido

4. **Portal do Cliente (Pós-Reunião)**
   - Resumo da reunião (gerado pela IA)
   - Plantas e renders para revisão
   - Feedback por cômodo (like/dislike + comentários)
   - Comparação com medidas reais (integração com trena digital)

5. **Comunicação Estruturada**
   - Itens de ação com status e responsável
   - Histórico completo de decisões
   - Notificações via WhatsApp (integração API)
   - Eliminação do "vai e volta" desestruturado

### 6.2 Features Avançadas (V2)

6. **Mood Board Inteligente**
   - IA sugere referências baseadas no perfil de estilo do cliente
   - Matching visual (CLIP) com catálogo de projetos
   - Board colaborativo arquiteto + cliente

7. **Geração de Visualizações por IA**
   - Variações de design baseadas em preferências (FLUX.2)
   - "E se fosse assim?" em tempo real
   - Sketch-to-render (ControlNet)

8. **Viewer 3D no Browser**
   - Walkthrough first-person do projeto
   - Compartilhável por link (sem app)
   - Anotações espaciais

9. **Analytics do Projeto**
   - Dashboard com métricas de engajamento do cliente
   - Tempo gasto revisando cada cômodo
   - Histórico de preferências ao longo das revisões

### 6.3 Features Premium (V3)

10. **VR Walkthrough** (Three.js + WebXR)
11. **AR Visualizer** (colocar móveis no espaço real)
12. **Catálogo de fornecedores** (integração com lojas BR)
13. **Geração 3D por IA** (Tripo/Meshy para mobiliário custom)
14. **Multi-profissional** (engenheiro, paisagista, decorador na mesma plataforma)

---

## 7. Tipos de Usuário

| Tipo | Descrição | Funções Principais |
|------|-----------|-------------------|
| **Arquiteto(a)** | Profissional que atende o cliente | Apresentar, capturar feedback, gerenciar projeto |
| **Cliente** | Pessoa contratando o projeto | Revisar, dar feedback, aprovar, compartilhar referências |
| **Colaborador** | Engenheiro, decorador, paisagista | Acessar projeto, contribuir na área específica |
| **Admin** | Proprietário do escritório | Gerenciar equipe, billing, analytics |

---

## 8. Fluxos e Documentação de Etapas

### Fluxo Principal

```
[1. Briefing Inicial]
    ↓
[2. Desenvolvimento do Projeto] ← Arquiteto trabalha no design
    ↓
[3. Reunião de Apresentação] ← Modo Reunião (transcrição + captura)
    ↓
[4. Revisão pelo Cliente] ← Portal do Cliente (em casa)
    ↓
[5. Feedback Estruturado] ← Cliente envia mudanças pela plataforma
    ↓
[6. Iteração do Projeto] ← Arquiteto ajusta
    ↓
[Repete 3-6 até aprovação]
    ↓
[7. Aprovação Final] ← Assinatura digital
    ↓
[8. Execução] ← Acompanhamento da obra
```

### Status de Ações

| Status | Quem | Descrição |
|--------|------|-----------|
| `aguardando_apresentação` | Arquiteto | Projeto em desenvolvimento |
| `em_reunião` | Ambos | Reunião ativa com captura |
| `aguardando_revisão` | Cliente | Pós-reunião, cliente revisando |
| `feedback_enviado` | Arquiteto | Cliente deu feedback, arquiteto revisa |
| `em_iteração` | Arquiteto | Ajustando projeto baseado no feedback |
| `aprovado` | Ambos | Projeto aprovado para execução |

---

## 9. Estimativa de Custos de API (uso moderado)

| Serviço | Uso Mensal | Custo Estimado |
|---------|-----------|----------------|
| Deepgram (transcrição) | ~100h reuniões | ~$200-400/mês |
| Claude API (sumarização + visão) | ~500 chamadas | ~$300-600/mês |
| FLUX.2 (geração de imagens) | ~1000 imagens | ~$50-100/mês |
| Vector DB (Pinecone/pgvector) | ~10K embeddings | ~$70-100/mês |
| **Total infra AI** | | **~$620-1,200/mês** |

**Modelo de precificação sugerido**: Repassar custo de IA como add-on ou tier premium. Base do SaaS cobre funcionalidades sem IA.

---

## 10. Perguntas a Responder para Atingir o Objetivo

### Produto & Mercado

1. **Quem é o ICP (Ideal Customer Profile)?** Escritórios pequenos (1-3 arquitetos)? Médios (4-15)? Grandes? Isso define pricing, features e go-to-market.

2. **Qual é o preço que o mercado paga?** Pesquisar willingness-to-pay de arquitetos brasileiros por ferramentas digitais. Vobi, que é o mais próximo no BR, não divulga preços.

3. **Qual é o TAM/SAM/SOM?** Brasil tem ~180K arquitetos registrados no CAU. Quantos fazem projeto residencial (target principal)?

4. **MVP ou Plataforma?** Começar com apenas o "Modo Reunião" + "Portal do Cliente"? Ou já lançar com IA desde o início?

5. **Mobile-first ou Desktop-first?** Arquiteto usa desktop no escritório. Cliente usa celular. Como equilibrar?

### Técnico

6. **Supabase é suficiente para real-time?** Supabase Realtime suporta o Modo Reunião (múltiplos devices sincronizados)?

7. **Storage de mídia**: Onde armazenar plantas, renders, imagens de referência? Supabase Storage? CDN dedicado?

8. **Modelo de AI on-demand vs pré-processado?** Transcrição é real-time. Mas sumarização pode ser batch (pós-reunião). Qual a expectativa do usuário?

9. **Privacidade de dados de reunião**: LGPD para gravação de áudio. Consentimento necessário? Retenção? Exclusão?

10. **Integração com ferramentas de CAD**: Arquitetos usam AutoCAD, SketchUp, Revit. Importação de plantas de qual formato?

### Negócio

11. **Modelo de receita**: SaaS mensal por escritório? Por projeto? Freemium + premium? IA como add-on?

12. **Go-to-market**: Marketing digital para arquitetos? Parcerias com CAU/associações? Influencers de arquitetura?

13. **Competição indireta**: WhatsApp + Google Drive já "funciona". Como convencer a mudar?

14. **Integrações prioritárias**: WhatsApp API (obrigatório no BR)? Google Calendar? Trello/Notion?

15. **Equipe necessária**: Solo founder com AI? Co-founder designer? Precisa de alguém de arquitetura?

### Validação

16. **Entrevistas com arquitetos**: Quantos arquitetos entrevistar antes de codar? Mínimo 10-15?

17. **Protótipo funcional ou mockup?** Validar com protótipo interativo (Figma) ou já com código funcional mínimo?

18. **Métrica de sucesso do MVP**: Qual a métrica que prova product-market fit? NPS? Retenção mensal? Uso em reuniões?

19. **Pricing discovery**: Como descobrir o preço ideal? Teste de Van Westendorp? Análise conjunta?

20. **Canal de feedback early-adopters**: Comunidade? Grupo WhatsApp? Beta fechado?
