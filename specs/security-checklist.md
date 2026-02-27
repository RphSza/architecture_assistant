# Architecture Assistant - Security Checklist

## Overview

Checklist de segurança baseado em OWASP Top 10 e best practices para SaaS.

---

## Pre-Deploy Checklist

### Input Validation

- [ ] Todos os inputs validados com Zod schemas
- [ ] Tamanho máximo definido para strings (prevent DoS)
- [ ] Tipos numéricos com range válido
- [ ] Enums para valores fixos
- [ ] Sanitização de HTML (se aceitar rich text)

### Authentication & Authorization

- [ ] Supabase Auth configurado corretamente
- [ ] JWT tokens com expiração adequada (15min access, 7d refresh)
- [ ] RLS policies em TODAS as tabelas
- [ ] Verificação de ownership em operações CRUD
- [ ] Rate limiting em endpoints de auth

### Row Level Security (RLS)

- [ ] Policy para SELECT (usuário vê apenas seus dados/workspace)
- [ ] Policy para INSERT (usuário só cria com seu ID)
- [ ] Policy para UPDATE (usuário só edita seus dados)
- [ ] Policy para DELETE (usuário só deleta seus dados)
- [ ] Testes automatizados para RLS

### API Security

- [ ] CORS configurado (whitelist de origens)
- [ ] Rate limiting (requests por IP/user)
- [ ] Helmet headers (NestJS)
- [ ] Request size limits
- [ ] Timeout configurado

### Secrets Management

- [ ] Nenhum secret no código (git)
- [ ] Secrets em variáveis de ambiente
- [ ] `.env` no `.gitignore`
- [ ] Rotação de secrets documentada

### File Upload (Reference Images, Floor Plans)

- [ ] Validar MIME type no servidor
- [ ] Limitar tamanho de arquivo
- [ ] Gerar nomes únicos (UUID)
- [ ] Armazenar fora do webroot (Supabase Storage)

---

## Compliance

### LGPD (Brasil)

- [ ] Consentimento para coleta de dados
- [ ] Direito de acesso aos dados
- [ ] Direito de exclusão (data deletion)
- [ ] Política de privacidade publicada
- [ ] Gravações de reuniões com consentimento explícito

---

## Checklist por Feature

```markdown
## Security Review - [Feature Name]

- [ ] Input validation (Zod schema)
- [ ] RLS policies (if new table)
- [ ] Rate limiting (if public endpoint)
- [ ] Auth required (if sensitive)
- [ ] Logging (security events)
- [ ] Error handling (no stack traces)
- [ ] Dependencies (audited)
```
