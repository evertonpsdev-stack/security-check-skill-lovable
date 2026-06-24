# References — security-check (1).zip

Docs extraídos do arquivo (8).

---

## `README.md`

# 🛡️ security-check

> A scoped security audit skill for **micro-SaaS built with vibe coding** (AI-generated code: Cursor, Copilot, Claude, Lovable, v0, Bolt).
> Catches the holes AI generates *systematically* — the ones no SAST scanner finds.

**[Claude Code](https://docs.claude.com/en/docs/claude-code) skill** · Markdown-based · 82-source research · Adversarial verification

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skill](https://img.shields.io/badge/Claude%20Code-Skill-8A2BE2)](https://docs.claude.com/en/docs/claude-code)
[![Wiki](https://img.shields.io/badge/docs-Wiki-blue)](https://github.com/renatodpaula/security-check/wiki)

🌐 **Languages / Idiomas:** **[English](#-english)** · **[Português](#-português)**

📖 **Full documentation:** [**Project Wiki →**](https://github.com/renatodpaula/security-check/wiki)

---

## 🇬🇧 English

### What is this?

`security-check` is a reusable **Claude Code skill** that runs a *scoped* security audit on a micro-SaaS shipped with vibe coding. It encodes the vulnerabilities LLMs produce in a **predictable**, repeatable way into an **orchestrator** that fans out sub-agents per risk category, consolidates findings, and produces a prioritized report (`SECURITY-AUDIT.md`) with ready-to-paste fix-prompts for Cursor/Claude.

It is built on research across **82 sources** (Vibeship, CheckVibe, Equixly, Infisical, OWASP Gen AI, vibe-audit) with **adversarial verification** to kill false positives.

### The core thesis

> **AI authenticates but does not authorize.**

AI generates working login/CRUD (it gets *who* you are right) but skips the admin gate / ownership check (*what* you're allowed to do). No SAST scanner catches this — it requires manual review. **It's the #1 hole in every vibe-coded app.**

A second principle: **a system prompt is NOT a security control.** If the app has an LLM feature, the boundary lives in code / DB role / token scope — never in the prompt. Prompt injection always wins.

### Who is it for?

Solo founders and small teams who ship SaaS with AI and need a **security gate before going paid** — without the enterprise overhead (SOC 2, WAF, pen-test).

### What makes it different?

It focuses on what generic SAST **doesn't** catch:

- 🔓 auth-without-authz (the #1 hole)
- 🗄️ disabled or theatrical RLS (`USING(true)`)
- 🔑 `service_role` key on the frontend
- 💳 Stripe webhook with no signature verification
- 🪪 committed secrets (history is forever → rotate)
- 💉 injection (SQL / command / XSS)

### How it works

The skill is an **orchestrator**. It does **not** fix code directly — it maps the stack, fans out sub-agents in parallel per risk category, consolidates findings, and writes a prioritized report with fix-prompts.

```
/security-check [optional path]
  │
  ├─ Step 0  Detect stack (Supabase? Stripe? Next? Deno? LLM feature?)
  ├─ Step 1  SECRETS FIRST — scan repo + git history, rotate anything leaked
  ├─ Step 2  Database boundary — RLS / Supabase Advisor / security_invoker views
  ├─ Step 3  Automatic SAST + deps (Semgrep/Opengrep + Trivy + npm audit)
  ├─ Step 4  Manual authz — admin gate + ownership + IDOR test (what tools miss)
  ├─ Step 5  Webhook & payment integrity (Stripe signature + idempotency)
  ├─ Step 6  Input validation + rate limit
  ├─ Step 7  Config hardening (debug, errors, logs, CORS, cookies, storage)
  ├─ Step 8  LLM feature pass (only if applicable)
  ├─ Step 9  Wire the scanner into CI
  └─ Report SECURITY-AUDIT.md prioritized (critical → high → medium)
```

The order is **non-negotiable**:

1. **Secrets first.** There's no fix after a leak — git history is forever. Rotate BEFORE anything else.
2. **Database boundary next.** In a Supabase app, RLS *is* the security. Everything else is secondary if `anon` reads every row.
3. **Automatic before manual.** Free SAST/deps catch the volume; human time goes to authz.
4. **Manual authz is what matters.** Scanners can't catch auth-without-authz. This is where the vibe-coded app bleeds.

### The 8 risk categories

| # | Category | Severity | Applies when |
|---|----------|----------|--------------|
| 1 | Secrets & credential exposure | 🔴 critical | always |
| 2 | Authorization (RLS / admin gate / ownership / IDOR) | 🔴 critical | always |
| 3 | Webhook & payment integrity (Stripe) | 🔴 critical | has Stripe/payment |
| 4 | Injection (SQL / command / XSS) | 🟠 high | always |
| 5 | Input validation & API hardening | 🟠 high | has routes/API |
| 6 | Vulnerable & hallucinated dependencies | 🟠 high | has a package manager |
| 7 | Insecure configuration & data exposure | 🟡 medium | always |
| 8 | LLM feature security | 🟡 medium | has an LLM feature |

### Adversarial verification (anti-false-positive)

SAST is noisy. Before a finding is marked real in the report:

- **Authz/IDOR:** confirm with a 2-real-account test (swap an ID), not just code reading.
- **Secret:** confirm it's a real key (prefix + entropy), not a placeholder/example.
- **Webhook:** confirm with `stripe trigger` forging a bad event → expect 400.
- **Dep CVE:** confirm the vulnerable version is actually in production (not just a devDep).

A finding that can't be confirmed goes into the report as `⚠ suspected — verify manually`, never `🔴 confirmed`.

### Output: `SECURITY-AUDIT.md`

- **Verdict:** `clean | threats_open | needs_human` + count per severity
- **Detected stack:** what Step 0 found
- **Findings:** table `category | severity | file:line | problem | fix`
- **Quick wins:** the 5 highest-ROI items
- **Fix-prompts:** ready-to-paste blocks for Cursor/Claude per critical finding
- **CI:** GitHub Action snippet for a continuous gate

A verdict of `threats_open > 0` means **do not launch** until the critical items are resolved.

### Tools (all free)

The minimal end-to-end stack: **Semgrep/Opengrep + Gitleaks + Trivy** (SAST + secrets + deps) and, if Supabase, the built-in **Security Advisor** (`get_advisors` via MCP). Stripe CLI for webhook testing. Full catalog in the [Wiki → Tools](https://github.com/renatodpaula/security-check/wiki/Tools).

### Installation

This is a Claude Code skill. Clone it into your skills directory:

```bash
git clone https://github.com/renatodpaula/security-check.git ~/.claude/skills/security-check
```

Then invoke it in Claude Code:

```
/security-check [optional path]
```

Or just say *"review my SaaS security"*, *"audit before launch"*, *"vibe coding security check"* — the skill triggers on intent.

### Repository structure

```
security-check/
├── SKILL.md                          # orchestrator: flow, fan-out, output
├── PRD.md                            # product requirements doc
├── README.md                         # this file
├── LICENSE                           # MIT
└── references/
    ├── methodology.md                # 10 steps: commands, fix-prompts, pass/fail
    ├── checklist.md                  # 8 categories, granular checks
    ├── vibe-coding-risks.md          # 12 patterns AI gets wrong + detection greps
    ├── tools.md                      # tool catalog (install + run)
    └── report-template.md            # SECURITY-AUDIT.md format
```

### Scope: what to skip on an MVP

Don't do SOC 2, WAF, bug bounty, or AI pen-test on a pre-traction micro-SaaS. The real attack surface of a vibe-coded app is **RLS policies + webhook signatures + authz**. Invest the hour there.

---

## 🇧🇷 Português

### O que é isto?

`security-check` é uma **skill reusável de Claude Code** que faz uma auditoria de segurança *escopada* em micro SaaS feito com vibe coding. Codifica as vulnerabilidades que LLMs geram de forma **previsível** e repetível num **orquestrador** que dispara sub-agents por categoria de risco, consolida findings e produz um relatório priorizado (`SECURITY-AUDIT.md`) com fix-prompts prontos pra colar no Cursor/Claude.

É baseada em research de **82 fontes** (Vibeship, CheckVibe, Equixly, Infisical, OWASP Gen AI, vibe-audit) com **verificação adversarial** pra matar falsos positivos.

### A tese central

> **IA autentica mas não autoriza.**

IA gera login/CRUD funcional (acerta *quem* você é) mas pula o admin gate / ownership check (*o que* você pode fazer). Nenhum scanner SAST pega isso — exige revisão manual. **É o furo #1 de todo app vibe-coded.**

Segundo princípio: **system prompt NÃO é controle de segurança.** Se o app tem feature de LLM, o boundary mora no código / DB role / escopo do token — nunca no prompt. Prompt injection sempre vence.

### Para quem é?

Solo founders e times pequenos que shippam SaaS com IA e precisam de um **gate de segurança antes de lançar pago** — sem o overhead de enterprise (SOC 2, WAF, pen-test).

### O que a diferencia?

Foca no que SAST genérico **não** pega:

- 🔓 auth-sem-authz (o furo #1)
- 🗄️ RLS desabilitada ou teatral (`USING(true)`)
- 🔑 chave `service_role` no frontend
- 💳 webhook Stripe sem verificação de assinatura
- 🪪 secrets commitados (history é pra sempre → rotacionar)
- 💉 injection (SQL / command / XSS)

### Como funciona

A skill é um **orquestrador**. **Não** corrige código direto — mapeia a stack, dispara sub-agents em paralelo por categoria de risco, consolida findings e escreve um relatório priorizado com fix-prompts.

```
/security-check [path opcional]
  │
  ├─ Passo 0  Detectar stack (Supabase? Stripe? Next? Deno? feature de LLM?)
  ├─ Passo 1  SECRETS FIRST — scan repo + git history, rotacionar o que vazou
  ├─ Passo 2  Boundary do banco — RLS / Supabase Advisor / views security_invoker
  ├─ Passo 3  SAST + deps automático (Semgrep/Opengrep + Trivy + npm audit)
  ├─ Passo 4  Authz na mão — admin gate + ownership + teste IDOR (o que tool não pega)
  ├─ Passo 5  Webhook & payment integrity (assinatura Stripe + idempotência)
  ├─ Passo 6  Input validation + rate limit
  ├─ Passo 7  Config hardening (debug, erros, logs, CORS, cookies, storage)
  ├─ Passo 8  LLM feature pass (só se aplicável)
  ├─ Passo 9  Wire do scanner no CI
  └─ Relatório SECURITY-AUDIT.md priorizado (critical → high → medium)
```

A ordem é **inegociável**:

1. **Secrets primeiro.** Pós-vazamento não tem fix — git history é pra sempre. Rotaciona ANTES de tudo.
2. **Boundary do banco depois.** Num app Supabase, RLS *é* a segurança. Tudo mais é secundário se `anon` lê todas as linhas.
3. **Automático antes do manual.** SAST/deps grátis pega o volume; a hora humana vai pro authz.
4. **Authz na mão é o que importa.** Scanner não pega auth-sem-authz. É aqui que o app vibe-coded sangra.

### As 8 categorias de risco

| # | Categoria | Severidade | Aplica se |
|---|-----------|------------|-----------|
| 1 | Secrets & exposição de credencial | 🔴 critical | sempre |
| 2 | Autorização (RLS / admin gate / ownership / IDOR) | 🔴 critical | sempre |
| 3 | Webhook & payment integrity (Stripe) | 🔴 critical | tem Stripe/pagamento |
| 4 | Injection (SQL / command / XSS) | 🟠 high | sempre |
| 5 | Input validation & hardening de API | 🟠 high | tem rotas/API |
| 6 | Dependências vulneráveis & alucinadas | 🟠 high | tem package manager |
| 7 | Configuração insegura & exposição de dados | 🟡 medium | sempre |
| 8 | Segurança de feature de LLM | 🟡 medium | tem feature de LLM |

### Verificação adversarial (anti-falso-positivo)

SAST gera ruído. Antes de marcar um finding como real no relatório:

- **Authz/IDOR:** confirme com teste de 2 contas reais (swap de ID), não só leitura de código.
- **Secret:** confirme que é chave real (prefixo + entropia), não placeholder/exemplo.
- **Webhook:** confirme com `stripe trigger` forjando evento ruim → espera 400.
- **Dep CVE:** confirme que a versão vulnerável está mesmo em produção (não só devDep).

Finding não confirmável vai pro relatório como `⚠ suspeito — verificar manualmente`, nunca como `🔴 confirmado`.

### Output: `SECURITY-AUDIT.md`

- **Veredito:** `clean | threats_open | needs_human` + contagem por severidade
- **Stack detectada:** o que o Passo 0 achou
- **Findings:** tabela `categoria | severidade | arquivo:linha | problema | fix`
- **Quick wins:** os 5 itens de maior ROI
- **Fix-prompts:** blocos prontos pra colar no Cursor/Claude por finding crítico
- **CI:** snippet de GitHub Action pra gate contínuo

Veredito `threats_open > 0` = **não lançar** até resolver os críticos.

### Ferramentas (todas grátis)

A stack mínima ponta-a-ponta: **Semgrep/Opengrep + Gitleaks + Trivy** (SAST + secrets + deps) e, se Supabase, o **Security Advisor** built-in (`get_advisors` via MCP). Stripe CLI pra testar webhook. Catálogo completo no [Wiki → Ferramentas](https://github.com/renatodpaula/security-check/wiki/Ferramentas).

### Instalação

Esta é uma skill de Claude Code. Clone no seu diretório de skills:

```bash
git clone https://github.com/renatodpaula/security-check.git ~/.claude/skills/security-check
```

Depois invoque no Claude Code:

```
/security-check [path opcional]
```

Ou só diga *"revisar segurança do meu SaaS"*, *"auditar antes de lançar"*, *"security check vibe coding"* — a skill dispara por intenção.

### Estrutura do repositório

```
security-check/
├── SKILL.md                          # orquestrador: fluxo, fan-out, output
├── PRD.md                            # documento de requisitos
├── README.md                         # este arquivo
├── LICENSE                           # MIT
└── references/
    ├── methodology.md                # 10 passos: comandos, fix-prompts, pass/fail
    ├── checklist.md                  # 8 categorias, checks granulares
    ├── vibe-coding-risks.md          # 12 padrões que IA gera errado + greps de detecção
    ├── tools.md                      # catálogo de ferramentas (install + run)
    └── report-template.md            # formato do SECURITY-AUDIT.md
```

### Escopo: o que pular no MVP

Não faça SOC 2, WAF, bug bounty ou pen-test de IA num micro SaaS pré-tração. A superfície real de um app vibe-coded é **RLS policies + webhook signatures + authz**. Invista a hora lá.

---

## 📚 Wiki

A documentação completa — metodologia de 10 passos, checklist granular, os 12 padrões de vibe coding, catálogo de ferramentas e formato do relatório — está no **[Wiki do projeto](https://github.com/renatodpaula/security-check/wiki)**.

## 🤝 Contributing

Issues e PRs são bem-vindos. A skill evolui conforme falsos-positivos/negativos aparecem no uso real. Abra uma issue descrevendo o padrão de vibe coding que escapou ou o falso positivo que apareceu.

## 👤 Author / Autor

**Renato de Paula**

- 📧 Email: [renato@renatodpaula.com.br](mailto:renato@renatodpaula.com.br)
- 📸 Instagram: [@renatodpaula.ai](https://instagram.com/renatodpaula.ai)
- 🐙 GitHub: [@renatodpaula](https://github.com/renatodpaula)

## 📄 License / Licença

[MIT](LICENSE) © 2026 Renato de Paula

---

## `PRD.md`

# PRD — security-check
_Skill de Claude Code · Última atualização: 2026-06-14_

## Visão geral

Skill reusável que faz auditoria de segurança escopada em micro SaaS feito com **vibe coding**
(código gerado por IA: Cursor, Copilot, Claude, Lovable, v0, Bolt). Codifica os furos que LLMs
geram de forma sistemática num orquestrador que dispara sub-agents por categoria de risco, consolida
findings e produz um relatório priorizado com fix-prompts. Baseada em research de **82 fontes**
(Vibeship, CheckVibe, Equixly, Infisical, OWASP Gen AI, vibe-audit) com verificação adversarial.

**Para quem:** solo founders e times pequenos que shippam SaaS com IA e precisam de um gate de
segurança antes de lançar pago — sem o overhead de enterprise (SOC 2, WAF, pen-test).

**Diferencial:** foca no que SAST genérico **não** pega — auth-sem-authz, RLS desabilitada,
`service_role` no frontend, webhook sem signature. A tese: *IA autentica mas não autoriza.*

## Escopo

**IN (v1):**
- Orquestração de auditoria em 10 passos com ordem inegociável (secrets → boundary → SAST → authz manual)
- 8 categorias de risco com checks granulares (`references/checklist.md`)
- 12 padrões vibe-coding-específicos com assinaturas procuráveis (`references/vibe-coding-risks.md`)
- Fan-out paralelo: 1 sub-agent por categoria
- Verificação adversarial anti-falso-positivo (IDOR com 2 contas, evento Stripe forjado, etc.)
- Relatório `SECURITY-AUDIT.md` priorizado com fix-prompts prontos pra Cursor/Claude
- Catálogo de ferramentas grátis com install + run (`references/tools.md`)
- Snippet de CI pra gate contínuo

**OUT (v1):**
- Correção automática de código (a skill **reporta**, não corrige — fix-prompt é a ponte)
- Compliance enterprise (SOC 2, ISO, WAF, bug bounty)
- Pen-test dinâmico / DAST
- Stacks fora de JS/TS + Supabase/Stripe/serverless (cobertura best-effort, não garantida)

## Requisitos (EARS)

- **REQ-1** — WHEN o usuário invoca `/security-check` THEN a skill SHALL detectar a stack
  (Supabase, Stripe, Next/Deno, auth, LLM) ANTES de auditar, e rodar só as categorias aplicáveis.
- **REQ-2** — WHEN a auditoria roda THEN a skill SHALL executar secrets-scan (repo + git history)
  como primeiro passo, e sinalizar rotação obrigatória de qualquer chave já commitada.
- **REQ-3** — WHEN a stack inclui Supabase THEN a skill SHALL checar RLS habilitada, ausência de
  policy `USING(true)`, e `security_invoker=on` em toda view de `public`.
- **REQ-4** — WHEN há rota mutável THEN a skill SHALL verificar JWT + admin gate/ownership e
  instruir teste IDOR com 2 contas, marcando finding como confirmado SOMENTE após o teste.
- **REQ-5** — WHEN a stack inclui Stripe THEN a skill SHALL verificar `constructEvent` no raw body
  e idempotência, e instruir teste de evento forjado esperando 400.
- **REQ-6** — WHEN a auditoria classifica um finding THEN a skill SHALL marcar como `🔴 confirmado`
  apenas o que passou verificação adversarial; o resto como `⚠ suspeito`.
- **REQ-7** — WHEN a auditoria termina THEN a skill SHALL gerar `SECURITY-AUDIT.md` com veredito
  (`clean|threats_open|needs_human`), findings `arquivo:linha`, quick wins e fix-prompts.
- **REQ-8** — WHEN o veredito tem qualquer crítico aberto THEN a skill SHALL recomendar **não lançar**
  até resolução.
- **REQ-9** — WHEN a auditoria fecha THEN a skill SHALL oferecer snippet de CI (`security.yml`) pra
  tornar o gate contínuo.

## Arquitetura

Skill markdown-based, padrão Claude Code (`SKILL.md` + `references/`). Sem código executável próprio —
orquestra ferramentas externas (Semgrep, Gitleaks, Trivy, Stripe CLI, Supabase Advisor) e sub-agents.

```
security-check/
├── SKILL.md                          # orquestrador: fluxo, fan-out, output
├── PRD.md                            # este doc
└── references/
    ├── methodology.md                # 10 passos: comandos, fix-prompts, pass/fail
    ├── checklist.md                  # 8 categorias, checks granulares
    ├── vibe-coding-risks.md          # 12 padrões IA + greps de detecção
    ├── tools.md                      # catálogo: install + run + o que pega
    └── report-template.md            # formato do SECURITY-AUDIT.md
```

## Rastreabilidade

| Componente | Arquivo | Implementa | Status |
|---|---|---|---|
| Orquestrador + fan-out | `SKILL.md` | REQ-1, REQ-6, REQ-7, REQ-8 | ✅ entregue |
| Metodologia 10 passos | `references/methodology.md` | REQ-2..REQ-5, REQ-9 | ✅ entregue |
| Checklist 8 categorias | `references/checklist.md` | REQ-2..REQ-5 | ✅ entregue |
| Riscos vibe-coding | `references/vibe-coding-risks.md` | REQ-4, REQ-6 | ✅ entregue |
| Catálogo de tools | `references/tools.md` | REQ-9 | ✅ entregue |
| Template de relatório | `references/report-template.md` | REQ-7, REQ-8 | ✅ entregue |

## Assumptions (defaults adotados, não confirmados)

- **Stack-alvo primária = JS/TS + Supabase/Stripe/serverless** — espelha o stack mais comum de vibe
  coding e o do projeto de origem. Outras stacks: cobertura best-effort. _Risco: app Python/Go/Rails
  tem cobertura parcial._
- **Skill reporta, não corrige** — escolhi separar auditoria de fix (fix-prompt como ponte) pra manter
  o gate auditável e evitar a skill introduzir bug "consertando". _Trade-off: usuário aplica o fix._
- **Invocação `/security-check`** assumida como trigger; ajustável no frontmatter.
- **Sem testes automatizados da própria skill** (é conteúdo markdown, não código) — validação é por uso.

## Validação (Done when)

- [x] `SKILL.md` com frontmatter válido (name + description com triggers)
- [x] 5 references cobrindo metodologia, checklist, riscos, tools, template
- [x] Toda categoria do checklist mapeia a ≥1 REQ
- [x] Ordem secrets-first explícita e justificada
- [x] Fan-out paralelo definido com tabela de aplicabilidade
- [ ] **Pendente:** dry-run da skill num repo vibe-coded real (validação de uso) — próximo passo
- [ ] **Pendente:** copiar/symlink pra `~/.claude/skills/` ou `~/.claude-monica/skills/` pra ativar

## Próximos passos

1. Ativar a skill: symlink/cópia de `~/Projetos/skills/security-check` → diretório de skills do Claude Code
2. Dry-run no Community-Intelligence (Supabase+Stripe+Deno) — valida REQ-1..REQ-9 num caso real
3. Iterar checklist conforme falsos-positivos/negativos aparecem no uso
```

---

## `SKILL.md`

---
name: security-check
description: >
  Auditoria de segurança escopada para micro SaaS feito com vibe coding (código gerado por IA).
  Use quando o usuário quiser revisar segurança de um app/SaaS gerado com IA (Cursor, Copilot,
  Claude, Lovable, v0, Bolt), antes de lançar um produto pago, ou após uma sessão de vibe coding.
  Cobre os furos que IA gera de forma sistemática: auth sem authz, RLS desabilitada, service_role
  no frontend, webhook Stripe sem verificação de assinatura, secrets commitados, injection.
  Triggers: "revisar segurança", "security check", "auditar meu saas", "antes de lançar",
  "/security-check", "vibe coding seguro", "checar vulnerabilidades".
---

# security-check

Auditoria de segurança para micro SaaS vibe-coded. Baseada em research de 82 fontes (Vibeship,
CheckVibe, Equixly, Infisical, OWASP Gen AI, vibe-audit) + verificação adversarial.

## Tese central

IA gera código que **autentica mas não autoriza**. Acerta QUEM você é (login/CRUD funciona),
pula O QUE você pode fazer (admin gate, ownership check). Nenhum scanner SAST pega isso — é
revisão manual. É o furo #1 de todo app vibe-coded.

Segundo princípio: **system prompt NÃO é controle de segurança.** Se o app tem feature de LLM,
o boundary mora no código / DB role / escopo do token, nunca no prompt. Prompt injection sempre vence.

## Quando rodar

- Antes de lançar um micro SaaS pago
- Depois de uma sessão de vibe coding que gerou rotas, auth, pagamento ou acesso a dados
- Periodicamente em CI (passo 9 da metodologia)
- Quando o usuário diz "revisar segurança" / "antes de lançar" / "/security-check"

## Como funciona

Esta skill é um **orquestrador**. Não corrige código direto — mapeia a stack, dispara
sub-agents em paralelo por categoria de risco, consolida findings, e gera um relatório
priorizado (`SECURITY-AUDIT.md`) com fix-prompts prontos pra colar no Cursor/Claude.

Fluxo:

```
/security-check [path opcional]
  │
  ├─ Passo 0  Detectar stack (Supabase? Stripe? Next? Deno? LLM feature?)
  ├─ Passo 1  SECRETS FIRST — scan repo + git history, rotacionar o que vazou
  ├─ Passo 2  Boundary do banco — RLS / Supabase Advisor / views security_invoker
  ├─ Passo 3  SAST + deps automático (Semgrep/Opengrep + Trivy + npm audit)
  ├─ Passo 4  Authz na mão — admin gate + ownership + IDOR test (o que tool não pega)
  ├─ Passo 5  Webhook & payment integrity (Stripe signature + idempotência)
  ├─ Passo 6  Input validation + rate limit
  ├─ Passo 7  Config hardening (debug, erros, logs, CORS, cookies, storage)
  ├─ Passo 8  LLM feature pass (só se aplicável)
  ├─ Passo 9  Wire scanner no CI
  └─ Relatório SECURITY-AUDIT.md priorizado (critical → high → medium)
```

## Passo 0 — Detectar a stack (sempre primeiro)

Antes de auditar, mapeie o que o app usa. Isso decide quais categorias se aplicam.

Cheque presença de:
- **Supabase** — `supabase` em deps, `createClient`, `.from(`, arquivos `supabase/`, migrations SQL, RLS policies
- **Stripe** — `stripe` em deps, `webhooks.constructEvent`, `whsec_`, rotas `/webhook`
- **Next.js / serverless** — `next`, edge functions, Deno (`Deno.env.get`), Vercel/Cloudflare functions
- **Auth** — magic link, JWT, sessões, `auth.getUser`, NextAuth, Clerk
- **LLM feature** — `openai`, `@anthropic-ai`, `anthropic`, chamadas a modelos, agentes
- **Pagamento custom / créditos** — qualquer entitlement gate

Comandos úteis:
```bash
# stack detection rápida
cat package.json 2>/dev/null | grep -E '"(supabase|stripe|next|openai|anthropic|@supabase|@anthropic)' || true
ls supabase/ 2>/dev/null
grep -rlE 'Deno\.env\.get|createClient|constructEvent' --include='*.ts' --include='*.js' . 2>/dev/null | head
```

Categorias só rodam se a stack as toca. Não force checagem de Stripe num app sem pagamento.

## Passos de execução

A metodologia completa de 10 passos (com comandos, fix-prompts e critérios pass/fail) está em
`references/methodology.md`. **Leia esse arquivo antes de executar.**

A regra de ordem é inegociável:
1. **Secrets primeiro.** Pós-vazamento não tem fix — git history é pra sempre. Rotaciona ANTES de tudo.
2. **Boundary do banco depois.** Num app Supabase, RLS É a segurança. Tudo mais é secundário se anon lê todas as linhas.
3. **Automático antes do manual.** SAST/deps grátis pega o volume; a hora humana vai pro authz.
4. **Authz na mão é o que importa.** Scanner não pega auth-sem-authz. É aqui que o app vibe-coded sangra.

## Delegação a sub-agents (paralelização)

Para auditar rápido sem estourar contexto, dispare **um sub-agent por categoria de risco** em
paralelo (um único bloco com múltiplas tool calls). Cada sub-agent:

- Recebe: a categoria do `references/checklist.md`, os arquivos relevantes da stack detectada, e o trecho de `references/vibe-coding-risks.md` da sua categoria
- Faz: grep/leitura focada, roda o comando de detecção, classifica cada finding (confirmado / suspeito / N/A)
- Retorna: lista de findings com `arquivo:linha`, severidade, e fix sugerido — **não corrige**, só reporta

O orquestrador consolida, deduplica, e escreve o `SECURITY-AUDIT.md`. Categorias para fan-out:

| Sub-agent | Categoria | Aplica se |
|---|---|---|
| `audit:secrets` | Secrets & credential exposure | sempre |
| `audit:authz` | RLS / admin gate / ownership / IDOR | sempre (crítico) |
| `audit:webhook` | Webhook & payment integrity | tem Stripe/pagamento |
| `audit:injection` | SQL / command / XSS | sempre |
| `audit:input` | Input validation + rate limit | tem rotas/API |
| `audit:deps` | Vulnerable + hallucinated deps | tem package manager |
| `audit:config` | Config & data exposure | sempre |
| `audit:llm` | LLM feature security | tem feature de LLM |

## Verificação adversarial (anti-falso-positivo)

SAST gera ruído. Antes de marcar um finding como real no relatório:
- **Authz/IDOR:** confirme com teste de 2 contas reais (swap de ID), não só leitura de código
- **Secret:** confirme que é chave real (prefixo + entropia), não placeholder/exemplo
- **Webhook:** confirme com `stripe trigger` forjando evento ruim → espera 400
- **Dep CVE:** confirme que a versão vulnerável está mesmo em produção (não só devDep)

Finding não confirmável vai pro relatório como `⚠ suspeito — verificar manualmente`, nunca como `🔴 confirmado`.

## Output: SECURITY-AUDIT.md

Use `references/report-template.md`. Estrutura:
- **Veredito**: `clean | threats_open | needs_human` + contagem por severidade
- **Stack detectada**: o que o Passo 0 achou
- **Findings**: tabela `categoria | severidade | arquivo:linha | problema | fix`
- **Quick wins**: os 5 itens de maior ROI (de `references/methodology.md`)
- **Fix-prompts**: bloco pronto pra colar no Cursor/Claude por finding crítico
- **CI**: snippet do GitHub Action pra gate contínuo

Veredito `threats_open > 0` = **não lançar** até resolver os críticos.

## Ferramentas

Catálogo completo (install + comando + o que pega) em `references/tools.md`. Todas grátis.
A única indispensável de ponta-a-ponta: **Semgrep/Opengrep + Gitleaks + Trivy** (SAST+secrets+deps)
e, se Supabase, o **Security Advisor built-in** (`get_advisors` via MCP).

## Escopo: o que pular no MVP

Não faça SOC 2, WAF, bug bounty ou pen-test de IA num micro SaaS pré-tração. A superfície real
de um app vibe-coded é **RLS policies + webhook signatures + authz**, não fluxos web crawláveis.
Invista a hora lá.

## Referências

- `references/methodology.md` — 10 passos com comandos, fix-prompts, pass/fail
- `references/checklist.md` — 8 categorias, todos os checks granulares
- `references/vibe-coding-risks.md` — 12 padrões que IA gera errado
- `references/tools.md` — catálogo de ferramentas (install + run)
- `references/report-template.md` — formato do SECURITY-AUDIT.md

---

## `references/checklist.md`

# Checklist — 8 categorias de risco

Checks granulares por categoria. Cada sub-agent do fan-out recebe a sua categoria daqui.
Prioridade: 🔴 critical · 🟠 high · 🟡 medium.

---

## 1. Secrets & Credential Exposure 🔴 critical

O modo de falha mais comum E mais destrutivo. Uma `sk_live_` ou `service_role` vazada = game over.

- [ ] Sem chave hardcoded: `sk_live_`/`sk_test_` (Stripe), `sk-ant-` (Anthropic), `sk-` (OpenAI), `AKIA` (AWS), `AIza` (Google), `ghp_`/`gho_` (GitHub), `eyJ` (JWT/service_role) em nenhum source
- [ ] `service_role` (Supabase) NUNCA no bundle do browser nem em env público (`NEXT_PUBLIC_`/`VITE_`) — só em Edge Function via `Deno.env.get()` ou env server
- [ ] `.env`/`.env.local`/`.env.production` não commitados — no `.gitignore` E nunca commitados historicamente (`git log --all -- '*.env'`)
- [ ] Sem connection string com credencial embutida (`postgres://user:ENV_VAR_PLACEHOLDER@host`)
- [ ] Sem bloco de private key (`-----BEGIN PRIVATE KEY-----`) commitado
- [ ] `whsec_` (Stripe), `re_` (Resend), keys de Luma/Notion lidos de env, nunca inline
- [ ] **Rotacionar** qualquer chave que já tocou um commit, mesmo removida — history é pra sempre

Tools: Gitleaks · `git log -p` · GitHub Push Protection · Vibeship Scanner

---

## 2. Authorization & Access Control (RLS / admin gate / ownership) 🔴 critical

**O blind spot #1 da IA.** Gera CRUD que autentica (QUEM) mas pula autorização (O QUÊ).

- [ ] Toda tabela com `ENABLE ROW LEVEL SECURITY` — Supabase Advisor zero "RLS disabled"
- [ ] Sem policy `USING (true)` permissiva; policies explícitas e separadas `anon` vs `authenticated`
- [ ] Toda view em `public` criada `WITH (security_invoker = on)` — PG15+ default é SECURITY DEFINER (owner=superuser, bypassa RLS, vaza PII pra anon)
- [ ] Toda Edge Function mutável valida JWT (`auth.getUser()`) E tem admin gate (`admins.is_admin`) ou ownership check antes de escrever
- [ ] Funções SECURITY DEFINER que retornam dado de membro têm admin/`auth.uid()` check interno + `SET search_path=''` + `REVOKE FROM PUBLIC/anon`
- [ ] Tabelas PII (members, email, phone, financeiro) SEM policy de SELECT pra `anon` — verificar direto
- [ ] Multi-tenant: toda query de dado de membro filtra por `community_id`/`tenant_id`; sem vazamento cross-tenant
- [ ] IDOR: trocar um ID no request não retorna dado de outro user/tenant — **testar com 2 contas**

Tools: Supabase Security Advisor · `get_advisors` (MCP) · teste IDOR manual 2 contas

---

## 3. Webhook & Payment Integrity (Stripe) 🔴 critical

IA escreve handler que confia no `req.body` sem verificar assinatura.

- [ ] Handler chama `stripe.webhooks.constructEvent(rawBody, sig, whsec)` e rejeita na falha
- [ ] Usa o **raw body** (não JSON parseado/re-stringificado) na verificação
- [ ] Idempotente: mesmo `event.id` processado uma vez (tabela de dedupe) — retry não dá double-grant
- [ ] Entitlement vem do webhook verificado, não de redirect de sucesso no cliente
- [ ] Preço/valor vem de Price ID server-side, não de amount do cliente

Tools: Stripe CLI (`stripe listen`/`stripe trigger`) · teste de evento forjado → 400

---

## 4. Injection (SQL / Command / XSS) 🟠 high

IA constrói SQL por concatenação, usa `dangerouslySetInnerHTML`, chama `eval`/`exec` em string interpolada.

- [ ] Todo SQL parametrizado / query builder — sem concatenação/f-string/template literal com input do user
- [ ] Sem `dangerouslySetInnerHTML`/`innerHTML`/`document.write`/`v-html` com input não-sanitizado
- [ ] Sem `[redacted by mitigation — Dynamic code execution]`/`dynamic-eval`/`exec()` em dado de request; sem `child_process.exec` com template literal; sem `subprocess(shell=True)`
- [ ] Sem `yaml.load` sem SafeLoader; sem `pickle.loads` em input não-confiável
- [ ] Resposta não reflete input não-filtrado (reflected XSS / template injection)

Tools: Semgrep/Opengrep · OWASP Top 10 A03

---

## 5. Input Validation & API Hardening 🟠 high

Rotas geradas aceitam `req.body` sem schema, sem rate limit.

- [ ] Bodies validados com schema (Zod/valibot) antes de usar
- [ ] Rate limit em auth (login, magic-link, OTP, reset de senha)
- [ ] Rate limit em endpoint que custa dinheiro (LLM, email via Resend, SMS) — anti cost-amplification
- [ ] Sem open redirect — destino validado contra allowlist, não cru do query param
- [ ] Confirmação de email no signup; sem criação ilimitada de conta
- [ ] Links de auth usam `hashed_token`, não `action_link` (action_link vaza URL interna do provider)

Tools: Supabase Auth rate-limit settings · teste curl em loop

---

## 6. Vulnerable & Hallucinated Dependencies 🟠 high

IA sugere versões outdated do training (CVE conhecido) e **inventa nomes de pacote** (slopsquatting).

- [ ] `npm audit`/`trivy` — zero Critical/High não-resolvido em deps de produção
- [ ] Toda dep existe de fato e é o pacote pretendido (guarda contra nome alucinado/typosquatted)
- [ ] Libs-chave atuais: `jsonwebtoken >=9`, `axios >=1.6`, `express >=4.19.2`, `lodash >=4.17.21`
- [ ] Lockfile commitado; sem `latest` flutuante em pacote sensível
- [ ] **Verificação de legitimidade:** `npm view` provar que existe ≠ legítimo — confirme repo real, downloads consistentes, mantido

Tools: Trivy + npm audit · Dependabot (grátis)

---

## 7. Insecure Configuration & Data Exposure 🟡 medium

IA deixa debug on, retorna stack trace ao cliente, loga PII, CORS wildcard.

- [ ] Debug off em prod (sem `app.debug=True`, `NODE_ENV=production`)
- [ ] Erro retorna código genérico ao cliente; stack trace / erro Postgres só server-side
- [ ] Sem PII, token ou secret em `console.log`/logs
- [ ] CORS não-wildcard quando `credentials:true`; origin restrito antes de expor a terceiros
- [ ] `httpOnly`+`Secure`+`SameSite` em cookie de sessão; HTTPS forçado
- [ ] Buckets de storage não-públicos por padrão; privados via signed URL com policy escopada

Tools: Supabase Security Advisor (storage/SSL) · devtools (cookies/CORS)

---

## 8. LLM Feature Security 🟡 medium (só se app expõe LLM)

Princípio: LLM é estocástico, system prompt NÃO é controle de segurança. Boundary no código/DB role.

- [ ] Agente usa role de DB least-privilege (NOLOGIN, sem BYPASSRLS), não `anon`/`service_role`/admin real
- [ ] JWT do agente custom, escopado, com expiry + rotação; nunca commitado
- [ ] Acesso só em views/funções específicas (allowlist), sem grant em tabela bruta
- [ ] Autorização no código/DB, não em system prompt (assuma prompt injection bem-sucedida)
- [ ] Conteúdo do user pro LLM tratado como não-confiável; tool calls que o LLM dispara são restritas
- [ ] Redação de PII antes de enviar dado a provider terceiro

Tools: OWASP Gen AI LLM Apps Checklist v1.1 · promptfoo (red-team, grátis)

---

## `references/methodology.md`

# Metodologia — 10 passos

Ordem de execução para auditar um micro SaaS vibe-coded. ~50 min para o passe completo.
A ordem **não** é arbitrária: secrets primeiro porque pós-vazamento não tem fix; boundary do
banco em seguida porque num app Supabase RLS é a segurança; automático antes do manual; authz
na mão por último porque é o que nenhum tool pega.

---

## Passo 1 — SECRETS FIRST (~10 min) 🔴 critical

Antes de qualquer outra coisa. Escaneie repo **e git history** por chaves commitadas.

```bash
# Gitleaks — repo + history
gitleaks detect --source . --redact -v

# fallback sem gitleaks: grep por prefixos conhecidos
grep -rE 'sk_live_|sk_test_|sk-ant-|sk-[A-Za-z0-9]{20}|AKIA[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{35}|ghp_|gho_|whsec_|re_[A-Za-z0-9]|eyJhbGci' \
  --include='*.ts' --include='*.js' --include='*.json' --include='*.env*' . 2>/dev/null

# history — chave que existiu em QUALQUER commit
git log -p --all -S 'sk_live_' | head
git log --all --full-history -- '*.env' '.env*'
```

**Pass quando:**
- Zero chaves reais no source (placeholders OK)
- `service_role` (Supabase) / `sk_live_` NUNCA no bundle do browser nem em env público (`NEXT_PUBLIC_`, `VITE_`)
- `.env` / `.env.local` / `.env.production` no `.gitignore` E nunca commitados historicamente
- Sem connection string com credencial embutida (`postgres://user:ENV_VAR_PLACEHOLDER@host`)
- Sem bloco de private key (`-----BEGIN PRIVATE KEY-----`)

**Regra de ferro:** qualquer chave que **um dia** tocou um commit deve ser **rotacionada agora**,
mesmo já removida. Git history é para sempre — assuma vazada.

**Hardening:** ativar GitHub Push Protection (grátis, Settings → Code security) para bloquear no push.

Fix-prompt: _"Move all hardcoded keys in [arquivo] to environment variables read via [Deno.env.get/process.env]. Replace with placeholder in any committed example file. List every key that needs rotation."_

---

## Passo 2 — BOUNDARY DO BANCO (~5 min) 🔴 critical

Num app Supabase, **RLS é o boundary**. Uma policy faltando = anon lê todas as linhas.

```bash
# via Supabase MCP (se disponível): get_advisors com type=security
# senão, SQL direto:
```
```sql
-- tabelas sem RLS habilitada
SELECT tablename FROM pg_tables t
WHERE schemaname='public'
  AND NOT EXISTS (SELECT 1 FROM pg_class c
    JOIN pg_namespace n ON n.oid=c.relnamespace
    WHERE c.relname=t.tablename AND n.nspname='public' AND c.relrowsecurity);

-- policies permissivas USING(true) (RLS teatral)
SELECT schemaname, tablename, policyname, qual
FROM pg_policies WHERE schemaname='public' AND qual='true';

-- views SECURITY DEFINER (bypassa RLS, vaza PII pra anon no PG15+)
SELECT viewname FROM pg_views v WHERE schemaname='public'
  AND NOT EXISTS (
    SELECT 1 FROM pg_class c WHERE c.relname=v.viewname
    AND 'security_invoker=on' = ANY(c.reloptions));
```

**Pass quando:**
- Toda tabela com `ENABLE ROW LEVEL SECURITY`; Supabase Advisor zero "RLS disabled"
- Sem policy `USING (true)`; policies explícitas e separadas para `anon` vs `authenticated`
- Toda view em `public` criada `WITH (security_invoker = on)` — PG15+ trata view como SECURITY DEFINER por padrão (roda como owner=superuser, bypassa RLS das tabelas base, vaza PII pra anon)
- Tabelas com PII (members, email, phone, financeiro) sem policy de SELECT para `anon`
- Funções SECURITY DEFINER que retornam dados de membro têm admin/`auth.uid()` check interno + `SET search_path=''` + `REVOKE FROM PUBLIC, anon`

Fix-prompt: _"Enable RLS on [tabela] and write explicit policies separating anon (no access) from authenticated (own rows only via auth.uid()). Recreate any public view WITH (security_invoker = on)."_

---

## Passo 3 — SAST + DEPS AUTOMÁTICO (~15 min) 🟠 high

Pega o volume: injection, XSS, CVE deps. Grátis e rápido.

```bash
# SAST
semgrep --config=auto .          # ou: opengrep --config=auto .

# deps — CVEs
npm audit --audit-level=high
trivy fs --scanners vuln .

# secrets (redundante mas barato)
gitleaks detect --source . --redact
```

Triagem por severidade: **fix todo Critical/High**. Medium/Low entram no relatório como backlog.
Use os fix-prompts do scanner para patchar com Cursor/Claude, depois **re-scan** para confirmar.

**Atenção dep hallucination (slopsquatting):** ~20% das refs de pacote geradas por IA não existem;
atacantes registram esses nomes. `npm view <pkg>` provar que existe **não** prova legitimidade —
confirme repo-fonte real, downloads consistentes, mantido. Nome colado a pacote popular = suspeito.

---

## Passo 4 — AUTHZ NA MÃO (a parte que tool não pega) 🔴 critical

**O furo #1 do vibe coding.** Para cada rota mutável / Edge Function, confirme manualmente:

1. **JWT validado?** (`auth.getUser()` ou equivalente) — identidade
2. **Admin gate OU ownership check?** — autorização. Mutação sem isso = qualquer logado escreve qualquer coisa
3. **IDOR test com 2 contas reais:** logue como user A, pegue um ID de recurso do user B, tente
   ler/editar via API trocando o ID. Deve dar 403/404, nunca retornar o dado do B.

```bash
# mapear rotas mutáveis sem gate óbvio
grep -rnE '(POST|PUT|PATCH|DELETE|insert\(|update\(|delete\(|upsert\()' \
  --include='*.ts' --include='*.js' src/ api/ supabase/functions/ 2>/dev/null

# IDOR manual (exemplo)
curl -H "Authorization: Bearer $TOKEN_USER_A" https://app/api/orders/<id-do-user-B>
# espera: 403/404 — se retorna o pedido do B, é IDOR
```

**Pass quando:** toda mutação tem JWT + (admin gate OU ownership); swap de ID entre 2 contas
não vaza nem permite escrita cross-account; multi-tenant filtra por `community_id`/`tenant_id`
em toda query de dados.

SAST **não acha isto.** É leitura humana + teste de 2 contas. Invista a maior fatia da hora aqui.

Fix-prompt: _"Add an ownership check to [rota]: after validating the JWT, confirm the requested resource belongs to auth.uid() before reading/mutating. Return 403 otherwise. Do the same for [outras rotas]."_

---

## Passo 5 — WEBHOOK & PAYMENT INTEGRITY 🔴 critical (se tem Stripe/pagamento)

IA escreve handler que dá parse no `req.body` e **confia** sem verificar assinatura — qualquer um
faz POST de um evento "payment succeeded" falso e libera feature paga.

```bash
# testa rejeição de evento forjado
stripe listen --forward-to localhost:PORT/api/webhook
stripe trigger payment_intent.succeeded   # evento legítimo assinado → deve processar
curl -X POST localhost:PORT/api/webhook -d '{"type":"payment_intent.succeeded"}'  # forjado → espera 400
```

**Pass quando:**
- Handler chama `stripe.webhooks.constructEvent(rawBody, sig, whsec)` e rejeita na falha de assinatura
- Usa o **raw body** (não JSON parseado/re-stringificado) na verificação
- Idempotente: mesmo `event.id` processado uma vez só (tabela de dedupe) — retry do Stripe não dá double-grant
- Entitlement vem do webhook **verificado**, não de redirect de sucesso no cliente (cliente não é confiável)
- Preços/valores vêm de Price IDs server-side, não de amount enviado pelo cliente

Fix-prompt: _"Rewrite the Stripe webhook handler to verify the signature with constructEvent against the raw request body, reject with 400 on failure, and dedupe by event.id for idempotency. Drive entitlement only from verified events."_

---

## Passo 6 — INPUT VALIDATION + RATE LIMIT 🟠 high

Rotas geradas por IA aceitam `req.body` sem schema e não têm throttle — habilita credential
stuffing, abuso de magic-link/OTP, e cost-amplification em endpoints que gastam dinheiro (LLM, email).

**Pass quando:**
- Bodies validados com schema (Zod/valibot) antes de usar — sem confiar na forma do `req.body`
- Rate limit em auth (login, magic-link, OTP, reset de senha)
- Rate limit em qualquer endpoint que custa dinheiro (LLM, envio de email, SMS)
- Sem open redirect — destino de redirect validado contra allowlist, não cru do query param
- Confirmação de email no signup; sem criação ilimitada de conta
- Links de auth usam `hashed_token`, não `action_link` (action_link vaza URL interna do provider)

Fix-prompt: _"Add Zod schema validation to [rota] and reject malformed bodies. Add rate limiting to all auth endpoints and to [endpoint que gasta]. Validate redirect targets against an allowlist."_

---

## Passo 7 — CONFIG HARDENING 🟡 medium

IA deixa debug ligado, retorna stack trace / erro de DB pro cliente, loga PII e token, CORS wildcard.

**Pass quando:**
- Debug off em prod (`NODE_ENV=production`, sem debug toolbar)
- Erro retorna código genérico ao cliente; stack trace / erro Postgres só no log server-side
- Sem PII, token ou secret em `console.log`
- CORS não-wildcard quando `credentials:true`; origin restrito antes de expor a terceiros
- Cookies de sessão com `httpOnly` + `Secure` + `SameSite`; HTTPS forçado
- Buckets de storage não-públicos por padrão; arquivos privados via signed URL com policy escopada

Fix-prompt: _"Turn off debug in production, return generic error codes to the client while logging full errors server-side, strip PII/tokens from logs, restrict CORS origin, set httpOnly+Secure+SameSite on session cookies, make storage buckets private with signed URLs."_

---

## Passo 8 — LLM FEATURE PASS 🟡 medium (só se tem feature de LLM)

Princípio: **LLM é estocástico, não é boundary auditável. System prompt NÃO é controle de segurança.**
Prompt injection sobrescreve instrução — a autorização tem que viver em código / DB role.

**Pass quando:**
- Agente de IA usa role de DB dedicada least-privilege (NOLOGIN, sem BYPASSRLS), não `anon`/`service_role`/admin real
- JWT do agente é custom, escopado, com expiry + rotação; nunca commitado
- Acesso só em views/funções específicas (allowlist), sem grant em tabela bruta — defesa em profundidade
- Autorização no código/DB, não em instrução de system prompt (assuma prompt injection bem-sucedida)
- Conteúdo do usuário enviado ao LLM tratado como não-confiável; tool/function calls que o LLM dispara são restritas
- Redação de PII antes de mandar dado pra provider terceiro

Ref: OWASP Gen AI LLM Apps Checklist v1.1 (genai.owasp.org).

---

## Passo 9 — SCANNER NO CI 🟠 high (faz a auditoria virar contínua)

Vibe coding shippa rápido — cada deploy é um novo evento de risco. O gate tem que ser automático.

```yaml
# .github/workflows/security.yml
name: security
on: [push, pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }   # history completo p/ gitleaks
      - uses: gitleaks/gitleaks-action@v2
      - run: npx semgrep --config=auto --error
      - run: npm audit --audit-level=high
```
Mais: Dependabot (grátis) abre PR de dep vulnerável; Push Protection bloqueia secret no push.

---

## Passo 10 — SKIP no MVP

Não faça **SOC 2, WAF, bug bounty, pen-test de IA** num micro SaaS pré-tração. A superfície real
é RLS + webhook signature + authz. Invista a hora lá, não em compliance de enterprise.

---

## Quick wins — 5 itens, 1 dia, ~80% do risco

1. **Scan secrets (repo + history) → rotacionar tudo que vazou** + ativar Push Protection. Mata o pior modo de falha.
2. **Supabase Advisor → RLS on em tudo, matar `USING(true)`, `security_invoker=on` em todas as views.** Fecha o vazamento de PII pra anon.
3. **Audit de authz + IDOR test com 2 contas** em toda mutação. Corrige o furo #1 que scanner não pega.
4. **Webhook Stripe: signature no raw body + idempotência;** forja evento → confirma 400. Impede "pago" grátis.
5. **Semgrep + Trivy + npm audit uma vez → fix Critical/High → wire no GitHub Action.** Pega o resto e torna contínuo.

---

## `references/report-template.md`

# Template — SECURITY-AUDIT.md

Formato do relatório gerado ao fim da auditoria. Preencha do disco — nunca fabrique finding.
Finding não confirmável vai como `⚠ suspeito`, nunca `🔴 confirmado`.

```markdown
---
audit: security-check
date: YYYY-MM-DD
target: <repo / app>
verdict: clean | threats_open | needs_human
threats_open: <N>
critical: <N>
high: <N>
medium: <N>
---

# Security Audit — <app>

## Veredito

**<clean | threats_open | needs_human>** — <N critical, N high, N medium>

> threats_open > 0 com qualquer critical = **NÃO LANÇAR** até resolver.

## Stack detectada

- Banco: <Supabase / Postgres / outro / nenhum>
- Pagamento: <Stripe / outro / nenhum>
- Runtime: <Next.js / Deno edge / Cloudflare / outro>
- Auth: <magic link / JWT / Clerk / outro>
- LLM feature: <sim/não — qual>

## Findings

| # | Categoria | Sev | Local | Problema | Fix |
|---|-----------|-----|-------|----------|-----|
| 1 | Authz | 🔴 | `api/orders.ts:42` | DELETE sem ownership check — IDOR confirmado (2 contas) | Adicionar `.eq('user_id', auth.uid())` antes do delete |
| 2 | Secrets | 🔴 | `lib/stripe.ts:3` | `sk_live_` hardcoded | Mover p/ env + **rotacionar** chave |
| 3 | RLS | 🔴 | tabela `profiles` | RLS disabled — anon lê tudo | `ENABLE ROW LEVEL SECURITY` + policy por `auth.uid()` |
| 4 | Webhook | 🟠 | `api/webhook.ts:10` | `constructEvent` ausente — evento forjável | Verificar assinatura no raw body, rejeitar 400 |
| ... | | | | | |

Legenda sev: 🔴 critical · 🟠 high · 🟡 medium · ⚠ suspeito (não confirmado)

## Quick wins (maior ROI — 1 dia)

1. <do methodology.md, adaptado aos findings reais>
2. ...

## Fix-prompts (colar no Cursor/Claude)

### Finding #1 — IDOR em api/orders.ts
> Add an ownership check to the DELETE handler in api/orders.ts: after validating the JWT,
> confirm the order belongs to auth.uid() before deleting. Return 403 otherwise.

### Finding #3 — RLS em profiles
> Enable RLS on the profiles table and write explicit policies: anon gets no access,
> authenticated reads/writes only rows where user_id = auth.uid().

<um bloco por finding crítico/high>

## CI — gate contínuo

Adicionar `.github/workflows/security.yml` (ver methodology Passo 9). Ativar Push Protection + Dependabot.

## Itens needs_human

<findings que exigem julgamento humano — decisão de negócio, trade-off, ambiguidade. Listar com contexto.>

## Escopo pulado (deliberado)

SOC 2 / WAF / bug bounty / pen-test — fora de escopo pra micro SaaS pré-tração.
```

## Regras de preenchimento

- **Veredito:** `threats_open` se há qualquer 🔴/🟠 aberto; `needs_human` se há item que precisa de
  decisão humana e nenhum critical aberto; `clean` só se zero aberto.
- **Local:** sempre `arquivo:linha` — clicável. Para finding de DB, nome da tabela/policy.
- **Confirmação adversarial:** authz/IDOR só vira 🔴 com teste de 2 contas; secret só com prefixo+entropia
  reais; webhook só com `stripe trigger` forjado → 400; CVE só se versão vulnerável está em produção.
- **Fix-prompt:** um por finding crítico/high, em inglês (melhor performance no Cursor/Claude), específico
  ao arquivo. Genérico não serve.

---

## `references/tools.md`

# Ferramentas — catálogo

Todas grátis. Setup em < 1h cada. A stack mínima indispensável: **Semgrep + Gitleaks + Trivy**
(SAST + secrets + deps) e, se Supabase, o **Security Advisor built-in**.

---

## Semgrep / Opengrep — SAST 🟠 indispensável

Engine de análise estática. Pega SQLi, command injection, XSS (`dangerouslySetInnerHTML`,
`innerHTML`), `eval`/`exec` em input, config insegura. Regras community cobrem a maioria dos
padrões de vuln que IA gera. Opengrep é o fork open-source drop-in.

```bash
# install
brew install semgrep   # ou: pip install semgrep   |   npx semgrep
# run
semgrep --config=auto .
semgrep --config=auto --error   # exit !=0 em finding (pra CI)
```
URL: https://semgrep.dev

---

## Gitleaks — secrets 🔴 indispensável

Scanner dedicado de secret. Acha chave hardcoded (Stripe, service_role/JWT Supabase, AWS, OpenAI,
Anthropic) no source **E no git history**. Rode standalone no CI mesmo sem outros scanners.

```bash
brew install gitleaks
gitleaks detect --source . --redact -v      # repo + history
gitleaks protect --staged                   # pre-commit
```
URL: https://github.com/gitleaks/gitleaks

---

## Trivy — deps/CVE 🟠 indispensável

Scanner de CVE em dependência. Pega pacote outdated sugerido por IA com CVE conhecido (axios SSRF,
jsonwebtoken alg confusion, lodash prototype pollution). Também escaneia container/IaC.

```bash
brew install trivy
trivy fs --scanners vuln .
```
URL: https://github.com/aquasecurity/trivy

---

## Supabase Security Advisor — RLS 🔴 (se Supabase)

Linter built-in. Flag RLS desabilitada, view SECURITY DEFINER vazando pra anon, policy faltando,
config exposta. **A ferramenta de maior valor pra essa stack** — RLS é o boundary.

- Dashboard: Database → Advisors → Security
- Via MCP: `get_advisors` com `type: security`
URL: https://supabase.com/docs/guides/database/database-advisors

---

## Stripe CLI — webhook 🔴 (se Stripe)

Testa verificação de assinatura e idempotência local. `stripe listen` encaminha eventos,
`stripe trigger` dispara evento de teste, e você forja evento ruim pra confirmar rejeição (400).

```bash
brew install stripe/stripe-cli/stripe
stripe login
stripe listen --forward-to localhost:PORT/api/webhook
stripe trigger payment_intent.succeeded
```
URL: https://docs.stripe.com/stripe-cli

---

## Dependabot + GitHub Push Protection — guardrails grátis 🟠

GitHub-native, set-and-forget. Dependabot abre PR pra dep vulnerável; Push Protection bloqueia
commit com secret detectado antes de chegar no remote.

- Push Protection: Settings → Code security → Secret scanning → Push protection
- Dependabot: `.github/dependabot.yml` ou Settings → Code security
URL: https://docs.github.com/code-security

---

## OWASP Gen AI LLM Apps Checklist v1.1 — LLM 🟡 (se feature de LLM)

Checklist autoritativo pra feature de LLM. Takeaway central: LLM é estocástico, system prompt NÃO
é controle de segurança — imponha authz em código/DB role, assuma prompt injection bem-sucedida.

URL: https://genai.owasp.org

---

## promptfoo — red-team de LLM 🟡 (se feature de LLM)

Testa prompt injection e jailbreak contra a feature de IA de forma automatizada.

```bash
npx promptfoo@latest redteam init
```
URL: https://promptfoo.dev

---

## Bundles (opcional)

- **Vibeship Scanner** (scanner.vibeship.co) — bundle hospedado: Opengrep + Trivy + Gitleaks +
  npm audit num scan só. Cola URL do GitHub → findings com fix-prompts prontos pra Cursor/Claude.
  MCP integration. Conveniência — não substitui entender o que cada um pega.

---

## Setup mínimo recomendado (1h)

```bash
brew install semgrep gitleaks trivy
# Supabase: ativar Advisor no dashboard (0 min)
# GitHub: ativar Push Protection + Dependabot (5 min)
# adicionar .github/workflows/security.yml (ver methodology Passo 9)
```

---

## `references/vibe-coding-risks.md`

# 12 riscos vibe-coding-específicos

Padrões que modelos de IA geram de forma **sistemática**. Não são bugs aleatórios — são vieses
previsíveis do código gerado por LLM. Cada sub-agent do fan-out lê o item da sua categoria para
saber o que procurar antes mesmo de rodar o scanner.

---

1. **Autenticação sem autorização** 🔴 — IA gera login/CRUD funcional (checa QUEM você é) mas
   omite o admin gate / ownership check (checa O QUE você pode fazer). Resultado: qualquer usuário
   logado bate em endpoint de admin ou lê linha de outro user. **O furo mais comum.** Nenhum SAST pega.

2. **RLS desabilitada ou `USING(true)`** 🔴 — IA cria tabela Supabase e esquece
   `ENABLE ROW LEVEL SECURITY`, ou escreve policy permissiva "allow all" pro código "só funcionar".
   `anon` então lê todas as linhas.

3. **Views default SECURITY DEFINER** 🔴 — IA cria view em `public` sem `security_invoker=on`.
   No PG15+ a view roda como owner (superuser) e bypassa a RLS das tabelas base, vazando PII pra
   `anon` (a chave publishable é pública).

4. **`service_role` no frontend** 🔴 — IA pega a chave mais forte pra contornar erro de RLS durante
   o dev e shippa no código cliente ou em env var pública. Comprometimento total.

5. **Chaves hardcoded + `.env` commitado** 🔴 — IA inlina chave (Stripe `sk_live_`, OpenAI/Anthropic
   `sk-`) direto no source e escreve `.env` que esquece de gitignorar, frequentemente espelhando
   padrões do training data.

6. **Webhook sem verificação** 🔴 — IA escreve handler de webhook Stripe/pagamento que dá parse e
   confia no `req.body` sem `constructEvent` — qualquer um forja um evento "pago". Costuma ser
   não-idempotente também, causando double-fulfillment no retry.

7. **SQL por concatenação** 🟠 — IA constrói query com f-string/template literal/concatenação em
   vez de parametrizada — SQLi clássico, especialmente em Edge Function com SQL raw.

8. **XSS via `dangerouslySetInnerHTML`/`innerHTML`** 🟠 — IA renderiza conteúdo do user direto no
   DOM pra feature funcionar, pulando sanitização.

9. **Sem input validation nem rate limit** 🟠 — rotas geradas confiam na forma do `req.body` e não
   têm throttle, habilitando credential stuffing, abuso de OTP/magic-link e cost-amplification em
   endpoint de LLM/email.

10. **Deps outdated e alucinadas** 🟠 — IA sugere versão velha do cutoff (CVE conhecido) e às vezes
    inventa nome de pacote que não existe — abre supply-chain via slopsquatting/typosquatting.

11. **Erro verboso + PII em log** 🟡 — IA deixa debug on, retorna stack trace / erro de DB ao cliente
    (info disclosure) e dá `console.log` em token e PII.

12. **System prompt como controle de segurança** 🟡 — pra feature de IA, o código gerado "impõe"
    regra instruindo o modelo no prompt — que prompt injection sobrescreve trivialmente. O boundary
    tem que estar no código/DB role, não no prompt.

---

## Como usar na auditoria

Cada padrão acima tem uma assinatura procurável. Antes de rodar SAST genérico, faça grep dirigido
por esses padrões — pega o que scanner de regra genérica perde:

```bash
# 3,4: service_role / chave forte no client
grep -rnE 'service_role|SERVICE_ROLE|NEXT_PUBLIC_.*(KEY|SECRET)|VITE_.*(KEY|SECRET)' src/ app/ 2>/dev/null

# 2: RLS — ver methodology Passo 2 (SQL)
# 6: webhook sem constructEvent
grep -rnL 'constructEvent' $(grep -rlE 'webhook|stripe' --include='*.ts' --include='*.js' . 2>/dev/null) 2>/dev/null

# 7: SQL string-built
grep -rnE '(query|sql|execute)\(\s*[`"'\''].*\$\{|\.\s*\+\s*req\.' --include='*.ts' --include='*.js' . 2>/dev/null

# 8: XSS sink
grep -rnE 'dangerouslySetInnerHTML|innerHTML\s*=|v-html|document\.write' src/ app/ 2>/dev/null

# 11: PII/token em log
grep -rnE 'console\.(log|error)\(.*(token|password|secret|email|cpf|phone)' --include='*.ts' --include='*.js' . 2>/dev/null
```

Finding de grep é **ponto de partida**, não veredito. Confirme contexto antes de marcar no relatório.
