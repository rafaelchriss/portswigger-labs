# HTTP Host Header Attacks — Índice de Labs

**Total:** 6 labs | **Nível:** Apprentice a Expert

Ataques ao Host header exploram a confiança implícita que desenvolvedores depositam no valor do header `Host`, assumindo que ele não é controlável pelo usuário. Na prática, qualquer cliente HTTP pode definir qualquer valor nesse header.

**Tipos de ataque:**
- Password Reset Poisoning — link de reset aponta para servidor do atacante
- Web Cache Poisoning — Host refletido é cacheado para outros usuários
- Authentication Bypass — Host: localhost concede acesso admin
- Routing-based SSRF — Host força roteamento para backend interno
- SSRF via URL Absoluta — URL absoluta na request line libera Host para manipulação

---

| # | Arquivo | Nome | Nível | Técnica |
|---|---------|------|-------|---------|
| 01 | [lab-01-basic-password-reset-poisoning.md](lab-01-basic-password-reset-poisoning.md) | Basic Password Reset Poisoning | Apprentice | Host → exploit server → token de reset no access log |
| 02 | [lab-02-dangling-markup.md](lab-02-dangling-markup.md) | Password Reset Poisoning via Dangling Markup | Expert | Host com `<a href` não fechado → email scanner vaza senha |
| 03 | [lab-03-web-cache-poisoning-ambiguous-requests.md](lab-03-web-cache-poisoning-ambiguous-requests.md) | Web Cache Poisoning via Ambiguous Requests | Practitioner | Dois headers Host → segundo refletido, cache usa primeiro |
| 04 | [lab-04-host-header-authentication-bypass.md](lab-04-host-header-authentication-bypass.md) | Host Header Authentication Bypass | Apprentice | Host: localhost → acesso ao painel admin restrito |
| 05 | [lab-05-routing-based-ssrf.md](lab-05-routing-based-ssrf.md) | Routing-based SSRF | Practitioner | Host com IP interno → roteamento para backend privado |
| 06 | [lab-06-ssrf-flawed-request-parsing.md](lab-06-ssrf-flawed-request-parsing.md) | SSRF via Flawed Request Parsing | Expert | URL absoluta na request line → Host livre para SSRF |

---

**Ferramentas:** Burp Suite, Burp Collaborator, Burp Intruder  
**Headers alternativos:** `X-Forwarded-Host`, `X-Host`, `X-Forwarded-Server`, `X-Original-Host`  
**Faixas internas comuns:** `192.168.0.0/24`, `10.0.0.0/8`, `172.16.0.0/12`
