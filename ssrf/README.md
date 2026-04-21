# SSRF — Server-Side Request Forgery

> Labs do PortSwigger Web Security Academy sobre SSRF.

## Índice

| # | Arquivo | Nome do Lab | Nível |
|---|---------|-------------|-------|
| 01 | [lab-01-ssrf-localhost-admin.md](lab-01-ssrf-localhost-admin.md) | Basic SSRF against the local server | Apprentice |
| 02 | [lab-02-ssrf-backend-system.md](lab-02-ssrf-backend-system.md) | Basic SSRF against another back-end system | Apprentice |
| 03 | [lab-03-ssrf-blacklist-bypass.md](lab-03-ssrf-blacklist-bypass.md) | SSRF with blacklist-based input filter | Practitioner |
| 04 | [lab-04-ssrf-whitelist-bypass.md](lab-04-ssrf-whitelist-bypass.md) | SSRF with whitelist-based input filter | Practitioner |
| 05 | [lab-05-ssrf-open-redirect.md](lab-05-ssrf-open-redirect.md) | SSRF with filter bypass via open redirection | Practitioner |
| 06 | [lab-06-blind-ssrf-referer.md](lab-06-blind-ssrf-referer.md) | Blind SSRF with out-of-band detection | Practitioner |
| 07 | [lab-07-blind-ssrf-shellshock.md](lab-07-blind-ssrf-shellshock.md) | Blind SSRF with Shellshock exploitation | Practitioner |

## Referência Rápida de Bypasses

| Filtro | Técnica de bypass |
|--------|------------------|
| Blacklist `localhost` | `127.1`, `2130706433`, `[::1]`, domínio → 127.0.0.1 |
| Blacklist `127.0.0.1` | `127.0.1`, octal `0177.0.0.01`, decimal `2130706433` |
| Blacklist `/admin` | Double URL encoding, maiúsculas `ADMIN` |
| Whitelist de domínio | Credenciais: `http://localhost@whitelist.com`, fragmento: `http://evil#whitelist.com` |
| Validação de URL relativa | Open redirect no mesmo domínio |
| Sem parâmetro visível | Headers: `Referer`, `X-Forwarded-For`, `X-Real-IP` |
