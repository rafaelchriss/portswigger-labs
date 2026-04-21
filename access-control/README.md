# Access Control Labs — PortSwigger Web Security Academy

Writeups completos dos labs de controle de acesso, incluindo IDOR, escalação de privilégios vertical e horizontal, bypass de autenticação e técnicas de contorno de restrições.

**Referência oficial:** https://portswigger.net/web-security/access-control

---

## Índice de Labs

| # | Arquivo | Nome do Lab | Nível | Técnica Principal | Objetivo |
|---|---------|-------------|-------|-------------------|----------|
| 01 | [lab-01-unprotected-admin.md](lab-01-unprotected-admin.md) | Unprotected Admin Functionality | Apprentice | robots.txt disclosure | Delete carlos |
| 02 | [lab-02-unprotected-admin-unpredictable-url.md](lab-02-unprotected-admin-unpredictable-url.md) | Unprotected Admin Functionality with Unpredictable URL | Apprentice | JavaScript source leak | Delete carlos |
| 03 | [lab-03-user-role-request-parameter.md](lab-03-user-role-request-parameter.md) | User Role Controlled by Request Parameter | Apprentice | Cookie manipulation (Admin=true) | Delete carlos |
| 04 | [lab-04-user-role-profile.md](lab-04-user-role-profile.md) | User Role Can Be Modified in User Profile | Apprentice | Mass assignment (roleid=2) | Delete carlos |
| 05 | [lab-05-url-bypass-x-original-url.md](lab-05-url-bypass-x-original-url.md) | URL-Based Access Control Can Be Circumvented | Apprentice | Header X-Original-URL | Delete carlos |
| 06 | [lab-06-method-based-bypass.md](lab-06-method-based-bypass.md) | Method-Based Access Control Can Be Circumvented | Apprentice | HTTP method switching (POST→GET) | Upgrade to admin |
| 07 | [lab-07-multi-step-no-access-control.md](lab-07-multi-step-no-access-control.md) | Multi-Step Process with No Access Control on One Step | Practitioner | Pular para confirmed=true | Upgrade to admin |
| 08 | [lab-08-referer-based-access-control.md](lab-08-referer-based-access-control.md) | Referer-Based Access Control | Practitioner | Forjar header Referer | Upgrade to admin |
| 09 | [lab-09-user-id-request-parameter.md](lab-09-user-id-request-parameter.md) | User ID Controlled by Request Parameter | Apprentice | IDOR simples (?id=carlos) | API key de carlos |
| 10 | [lab-10-unpredictable-user-ids.md](lab-10-unpredictable-user-ids.md) | User ID Controlled by Request Parameter with Unpredictable User IDs | Apprentice | GUID exposto em posts do blog | API key de carlos |
| 11 | [lab-11-data-leakage-redirect.md](lab-11-data-leakage-redirect.md) | User ID Controlled by Request Parameter with Data Leakage in Redirect | Apprentice | Interceptar resposta 302 | API key de carlos |
| 12 | [lab-12-password-disclosure.md](lab-12-password-disclosure.md) | User ID Controlled by Request Parameter with Password Disclosure | Apprentice | IDOR + campo de senha no HTML | Senha do admin |
| 13 | [lab-13-idor-file-number.md](lab-13-idor-file-number.md) | Insecure Direct Object References (IDOR) | Apprentice | Iterar número de arquivo (/1.txt) | Login como carlos |

---

## Distribuição por Nível

| Nível | Quantidade | Labs |
|-------|-----------|------|
| Apprentice | 11 | 01, 02, 03, 04, 05, 06, 09, 10, 11, 12, 13 |
| Practitioner | 2 | 07, 08 |
| Expert | 0 | — |

---

## Payloads de Referência Rápida

```
Cookie: Admin=true
{"email":"test@test.com","roleid":2}
GET / HTTP/1.1 + X-Original-URL: /admin
GET /admin-roles?username=wiener&action=upgrade  (método GET em vez de POST)
POST /admin-roles: action=upgrade&confirmed=true&username=wiener
GET /admin-roles?... + Referer: https://[lab]/admin
GET /my-account?id=carlos
GET /my-account?id=administrator
GET /download-transcript/1.txt
```
