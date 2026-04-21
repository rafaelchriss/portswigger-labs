# Information Disclosure — Índice de Labs

**Total:** 5 labs | **Nível:** Apprentice

Information Disclosure ocorre quando um site revela involuntariamente informações sensíveis — versões de software, credenciais, código-fonte ou dados internos — que podem habilitar ataques subsequentes.

**Técnicas de descoberta:**
- `robots.txt` — revela diretórios "ocultos"
- Comentários no HTML — referencias a páginas de debug
- Métodos HTTP não padrão — TRACE revela headers internos
- Diretório `.git` exposto — histórico completo de commits
- Arquivos de backup — `.bak`, `.php~`, `.old`, `.swp`

---

| # | Arquivo | Nome | Nível | Técnica |
|---|---------|------|-------|---------|
| 01 | [lab-01-error-messages.md](lab-01-error-messages.md) | Information Disclosure in Error Messages | Apprentice | productId inválido → stack trace com versão do framework |
| 02 | [lab-02-debug-page.md](lab-02-debug-page.md) | Information Disclosure on Debug Page | Apprentice | Comentário HTML → phpinfo.php → SECRET_KEY |
| 03 | [lab-03-backup-files.md](lab-03-backup-files.md) | Source Code Disclosure via Backup Files | Apprentice | robots.txt → /backup → .bak com senha hardcoded |
| 04 | [lab-04-authentication-bypass-trace.md](lab-04-authentication-bypass-trace.md) | Authentication Bypass via Information Disclosure | Apprentice | TRACE revela X-Custom-IP-Authorization → bypass admin |
| 05 | [lab-05-version-control-history.md](lab-05-version-control-history.md) | Information Disclosure in Version Control History | Apprentice | .git exposto → git diff → senha do admin em commit |

---

**Ferramentas:** wget, git, Burp Proxy  
**Comandos-chave:** `wget -r /.git/`, `git log --oneline`, `git diff`, `TRACE /endpoint`
