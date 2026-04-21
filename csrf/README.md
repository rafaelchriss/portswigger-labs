# CSRF — Cross-Site Request Forgery

Exploits e soluções dos labs de CSRF da PortSwigger Web Security Academy.

> Referência: https://portswigger.net/web-security/csrf

---

## Índice de Labs

| # | Arquivo | Nome | Nível |
|---|---------|------|-------|
| 01 | [lab-01-no-defenses.md](lab-01-no-defenses.md) | CSRF Vulnerability with No Defenses | Apprentice |
| 02 | [lab-02-token-depends-on-method.md](lab-02-token-depends-on-method.md) | CSRF Where Token Validation Depends on Request Method | Practitioner |
| 03 | [lab-03-token-depends-on-presence.md](lab-03-token-depends-on-presence.md) | CSRF Where Token Validation Depends on Token Being Present | Practitioner |
| 04 | [lab-04-token-not-tied-to-session.md](lab-04-token-not-tied-to-session.md) | CSRF Where Token Is Not Tied to User Session | Practitioner |
| 05 | [lab-05-token-tied-to-non-session-cookie.md](lab-05-token-tied-to-non-session-cookie.md) | CSRF Where Token Is Tied to Non-Session Cookie | Practitioner |
| 06 | [lab-06-token-duplicated-in-cookie.md](lab-06-token-duplicated-in-cookie.md) | CSRF Where Token Is Duplicated in Cookie | Practitioner |
| 07 | [lab-07-samesite-lax-method-override.md](lab-07-samesite-lax-method-override.md) | SameSite Lax Bypass via Method Override | Practitioner |
| 08 | [lab-08-samesite-strict-client-side-redirect.md](lab-08-samesite-strict-client-side-redirect.md) | SameSite Strict Bypass via Client-Side Redirect | Practitioner |
| 09 | [lab-09-samesite-strict-sibling-domain-cswsh.md](lab-09-samesite-strict-sibling-domain-cswsh.md) | SameSite Strict Bypass via Sibling Domain (CSWSH) | Practitioner |

---

## Resumo das Técnicas

| Técnica de Bypass | Labs |
|-------------------|------|
| Sem defesa alguma | 01 |
| Bypass via método HTTP (GET) | 02 |
| Remoção do parâmetro de token | 03 |
| Token não vinculado à sessão | 04 |
| CRLF injection + cookie csrfKey | 05 |
| Double submit bypass via CRLF | 06 |
| SameSite Lax + method override `_method` | 07 |
| SameSite Strict + gadget de redirect JS | 08 |
| SameSite Strict + XSS em sibling domain | 09 |
