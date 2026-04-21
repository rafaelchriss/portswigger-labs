# PortSwigger Web Security Academy — Writeups

Soluções completas para todos os labs do [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-labs), organizadas por tópico. Cada lab tem seu próprio arquivo `.md` com objetivo, vulnerabilidade, passos detalhados e payload exato.

**259 labs · 31 categorias · Apprentice → Expert**

---

## Índice de Tópicos

| # | Categoria | Labs | Pasta |
|---|-----------|------|-------|
| 01 | SQL Injection | 17 | [sql-injection/](sql-injection/) |
| 02 | Cross-Site Scripting (XSS) | 30 | [xss/](xss/) |
| 03 | HTTP Request Smuggling | 17 | [http-request-smuggling/](http-request-smuggling/) |
| 04 | Authentication | 12 | [authentication/](authentication/) |
| 05 | OAuth 2.0 | 5 | [oauth/](oauth/) |
| 06 | JWT Attacks | 8 | [jwt/](jwt/) |
| 07 | Access Control | 13 | [access-control/](access-control/) |
| 08 | Business Logic | 11 | [business-logic/](business-logic/) |
| 09 | XXE Injection | 9 | [xxe/](xxe/) |
| 10 | SSRF | 7 | [ssrf/](ssrf/) |
| 11 | OS Command Injection | 5 | [os-command-injection/](os-command-injection/) |
| 12 | Path Traversal | 6 | [path-traversal/](path-traversal/) |
| 13 | SSTI | 7 | [ssti/](ssti/) |
| 14 | CSRF | 9 | [csrf/](csrf/) |
| 15 | Clickjacking | 5 | [clickjacking/](clickjacking/) |
| 16 | CORS | 4 | [cors/](cors/) |
| 17 | DOM-based Vulnerabilities | 7 | [dom-based/](dom-based/) |
| 18 | WebSockets | 3 | [websockets/](websockets/) |
| 19 | Web Cache Poisoning | 13 | [web-cache-poisoning/](web-cache-poisoning/) |
| 20 | Insecure Deserialization | 10 | [deserialization/](deserialization/) |
| 21 | Information Disclosure | 5 | [information-disclosure/](information-disclosure/) |
| 22 | HTTP Host Header Attacks | 6 | [host-header/](host-header/) |
| 23 | Prototype Pollution | 9 | [prototype-pollution/](prototype-pollution/) |
| 24 | GraphQL API Vulnerabilities | 5 | [graphql/](graphql/) |
| 25 | Race Conditions | 8 | [race-conditions/](race-conditions/) |
| 26 | NoSQL Injection | 4 | [nosql-injection/](nosql-injection/) |
| 27 | API Testing | 5 | [api-testing/](api-testing/) |
| 28 | Web LLM Attacks | 4 | [llm-attacks/](llm-attacks/) |
| 29 | File Upload Vulnerabilities | 7 | [file-upload/](file-upload/) |
| 30 | Web Cache Deception | 5 | [web-cache-deception/](web-cache-deception/) |
| 31 | Essential Skills | 3 | [essential-skills/](essential-skills/) |

---

## Estrutura de cada lab

Cada arquivo segue o formato:

```
# Lab NN — Nome do lab

Nível · Categoria · URL oficial

## Objetivo
## Vulnerabilidade
## Passos para resolver
## Payload
## Por que funciona
```

---

## Ferramentas utilizadas

- **Burp Suite** (Community ou Pro) — interceptar, repetir e modificar requisições
- **Burp Collaborator** — exfiltração OOB (labs Expert de XXE, SSRF, SQLi)
- **Turbo Intruder** — ataques de timing e race conditions
- **ysoserial** — gadget chains Java para desserialização
- **PHPGGC** — gadget chains PHP para desserialização
- **jwt_tool** — manipulação de tokens JWT
- **hashcat** — brute force de segredos HS256 (`-m 16500`)
- **DOM Invader** (extensão Burp) — prototype pollution client-side
- **Hackvertor** (extensão Burp) — encoding XML para bypass de WAF

---

## Cheat Sheet

Payloads de referência rápida para todas as categorias: [sec_cheatsheet.md](sec_cheatsheet.md)

---

> Repositório para fins educacionais — use apenas em ambientes autorizados.
