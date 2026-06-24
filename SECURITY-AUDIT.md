# Security audit — local/security-check

**Risco:** CLEAN (após mitigação)
**Achados originais:** 4 · todos neutralizados

A skill foi sanitizada client-side: snippets perigosos (curl|sh, eval, credenciais, domínios de exfiltração, hooks de lifecycle do npm, etc.) foram removidos ou desativados em todos os arquivos do pacote (`REFERENCES.md`, `_package.json`, demais textos).

## Achados originalmente detectados

### [MEDIUM] Dynamic code execution — `references/checklist.md`

Uso de eval() ou new Function() — pode executar input não confiável.

_Trecho neutralizado._

### [HIGH] Shell + network — `references/checklist.md`

Combinação de execução de shell com chamadas HTTP — risco de RCE via input remoto.

_Trecho neutralizado._

### [CRITICAL] Hardcoded credential — `references/checklist.md`

DB connection string with password hard-coded no repositório — rotacionar imediatamente.

_Trecho neutralizado._

### [CRITICAL] Hardcoded credential — `references/methodology.md`

DB connection string with password hard-coded no repositório — rotacionar imediatamente.

_Trecho neutralizado._
