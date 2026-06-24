---
name: security-check-skill-lovable
description: Use when the user wants to use, integrate, configure, or build with security-check — Skill gerada a partir do arquivo security-check (1).zip. Activate when the conversation mentions security-check.
---

# security-check

> Skill gerada a partir do arquivo security-check (1).zip.

**Repository:** https://github.com/local/security-check
**Language:** —  ·  **Stars:** 0  ·  **License:** —


## When to use this skill

Use when the user wants to use, integrate, configure, or build with security-check — Skill gerada a partir do arquivo security-check (1).zip. Activate when the conversation mentions security-check.

## Capabilities (from README)

- 🔓 auth-without-authz (the #1 hole)
- 🗄️ disabled or theatrical RLS (USING(true))
- 🔑 servicerole key on the frontend
- 💳 Stripe webhook with no signature verification
- 🪪 committed secrets (history is forever → rotate)
- 💉 injection (SQL / command / XSS)
- Authz/IDOR: confirm with a 2-real-account test (swap an ID), not just code reading.
- Secret: confirm it's a real key (prefix + entropy), not a placeholder/example.

## Workflow

1. **Orient** — Confirm what the user wants to do with security-check.
2. **Recall** — Abra `REFERENCES.md` e localize a seção do doc relevante (mirror dos paths originais).
3. **Configure** — Walk through installation/setup; ask for missing env vars or credentials.
4. **Build** — Generate code/config that matches the conventions in the docs.
5. **Validate** — Run the project's own checks (tests, lints, smoke calls) before declaring done.
6. **Cite** — Quando responder, mencione qual seção de `REFERENCES.md` você usou.

## Conventions

- Prefer official APIs/CLI documented in the repo over third-party wrappers.
- Surface required env vars and secrets explicitly; never inline real values.
- If the repo ships a CLI, prefer its commands over re-implementing logic.

## Sanitização de Dados (DLP — obrigatório)

Esta skill opera sob política **Zero Trust**. Antes de qualquer resposta, log ou
artefato gerado:

- **Nunca** exponha em logs, UI pública ou commits: chaves de API, tokens, senhas,
  strings de conexão, JWTs, dados de PII (CPF, CNPJ, e-mail real, telefone) ou
  conteúdo de arquivos `.env` reais.
- Ao citar valores sensíveis, substitua por placeholder: `ENV_VAR_PLACEHOLDER`,
  `*****` ou `<REDACTED>`.
- Toda credencial deve ser lida via `process.env.NOME_DA_VAR` — nunca hard-coded.
- Arquivos de configuração entregues ao usuário devem ser **templates** sem valores
  reais (ex.: `.env.example` com `API_KEY=ENV_VAR_PLACEHOLDER`).
- Antes de enviar dados do usuário a APIs terceiras, valide o destino e mascare
  PII que não seja estritamente necessária à chamada.

## Mitigar Riscos de Dados (mecanismo de ação)

Quando o usuário pedir **"mitigar riscos"**, **"sanitizar"** ou for solicitar
deploy/publicação, execute este protocolo antes de qualquer outra coisa:

1. **Validar** — varra o contexto atual e os arquivos gerados procurando:
   `sk_live_*`, `sk_test_*`, `pk_live_*`, `whsec_*`, `AIzaSy*`, `ghp_*`,
   `AKIA*`, `xox[baprs]-*`, `SG.*`, JWTs (`eyJ...`), connection strings
   (`postgres://user:ENV_VAR_PLACEHOLDER@...`), CPF/CNPJ, e arquivos `.env` com valores reais.
2. **Interromper** — se algum padrão for encontrado, **pare o fluxo** e reporte
   o achado ao usuário antes de prosseguir. Não gere, não envie, não comite.
3. **Mascarar** — substitua o valor sensível por `ENV_VAR_PLACEHOLDER` (ou
   `*****` para PII) tanto no código quanto em logs/respostas.
4. **Corrigir o código** — converta chamadas inseguras (`fetch("https://api/?key=ABC123")`,
   credenciais inline em headers/SDK) para usar `process.env.X` e instrua o
   usuário a configurar a variável no ambiente.
5. **Substituir `.env` por `.env.example`** — se um `.env` real for detectado,
   gere um `.env.example` com placeholders e remova o arquivo original.
6. **Reportar** — ao final, devolva um sumário: o que foi mascarado, o que foi
   substituído, e quais ações o usuário ainda precisa executar (rotacionar
   chaves vazadas, configurar variáveis de ambiente, revisar diffs).

Se algum risco crítico não puder ser mitigado automaticamente, **recomende não
publicar** o artefato e oriente revisão manual.

## Reference index (consolidado em REFERENCES.md)

- `README.md` (consultar seção em `REFERENCES.md`)
- `PRD.md` (consultar seção em `REFERENCES.md`)
- `SKILL.md` (consultar seção em `REFERENCES.md`)
- `references/checklist.md` (consultar seção em `REFERENCES.md`)
- `references/methodology.md` (consultar seção em `REFERENCES.md`)
- `references/report-template.md` (consultar seção em `REFERENCES.md`)
- `references/tools.md` (consultar seção em `REFERENCES.md`)
- `references/vibe-coding-risks.md` (consultar seção em `REFERENCES.md`)
- `_metadata.json` — Repo metadata snapshot.


## Complete repository map

```
- LICENSE
- PRD.md
- README.md
  - checklist.md
  - methodology.md
  - report-template.md
  - tools.md
  - vibe-coding-risks.md
- SKILL.md
```
