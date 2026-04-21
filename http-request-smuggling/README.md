# HTTP Request Smuggling — Labs PortSwigger

Cobertura completa dos 17 labs de HTTP Request Smuggling da PortSwigger Web Security Academy.  
Fonte: `/home/rafael/sec_smuggling.md`

---

## Índice de Labs

| # | Nome | Nível | Tipo de Smuggling | Link |
|---|------|-------|-------------------|------|
| 01 | Basic CL.TE vulnerability | Practitioner | CL.TE | [lab-01-basic-cl-te.md](lab-01-basic-cl-te.md) |
| 02 | Basic TE.CL vulnerability | Practitioner | TE.CL | [lab-02-basic-te-cl.md](lab-02-basic-te-cl.md) |
| 03 | Obfuscating the TE header | Practitioner | TE.TE → TE.CL | [lab-03-obfuscating-te-header.md](lab-03-obfuscating-te-header.md) |
| 04 | Confirming CL.TE via differential responses | Practitioner | CL.TE | [lab-04-confirming-cl-te-differential.md](lab-04-confirming-cl-te-differential.md) |
| 05 | Confirming TE.CL via differential responses | Practitioner | TE.CL | [lab-05-confirming-te-cl-differential.md](lab-05-confirming-te-cl-differential.md) |
| 06 | Bypass front-end security controls (CL.TE) | Practitioner | CL.TE | [lab-06-bypass-frontend-controls-cl-te.md](lab-06-bypass-frontend-controls-cl-te.md) |
| 07 | Bypass front-end security controls (TE.CL) | Practitioner | TE.CL | [lab-07-bypass-frontend-controls-te-cl.md](lab-07-bypass-frontend-controls-te-cl.md) |
| 08 | Reveal front-end request rewriting | Practitioner | CL.TE | [lab-08-reveal-frontend-rewriting.md](lab-08-reveal-frontend-rewriting.md) |
| 09 | Capture other users' requests | Practitioner | CL.TE | [lab-09-capture-other-users-requests.md](lab-09-capture-other-users-requests.md) |
| 10 | Deliver reflected XSS | Practitioner | CL.TE | [lab-10-reflected-xss.md](lab-10-reflected-xss.md) |
| 11 | Response queue poisoning via H2.TE | Expert | H2.TE | [lab-11-response-queue-poisoning-h2-te.md](lab-11-response-queue-poisoning-h2-te.md) |
| 12 | H2.CL request smuggling | Expert | H2.CL | [lab-12-h2-cl-smuggling.md](lab-12-h2-cl-smuggling.md) |
| 13 | HTTP/2 smuggling via CRLF injection | Expert | H2.TE + CRLF | [lab-13-http2-crlf-injection.md](lab-13-http2-crlf-injection.md) |
| 14 | HTTP/2 TE via CRLF injection (Request Splitting) | Expert | H2.TE + CRLF | [lab-14-http2-te-crlf-request-splitting.md](lab-14-http2-te-crlf-request-splitting.md) |
| 15 | CL.0 request smuggling | Practitioner | CL.0 | [lab-15-cl0-smuggling.md](lab-15-cl0-smuggling.md) |
| 16 | Web cache poisoning | Expert | CL.TE | [lab-16-web-cache-poisoning.md](lab-16-web-cache-poisoning.md) |
| 17 | Web cache deception | Expert | CL.TE | [lab-17-web-cache-deception.md](lab-17-web-cache-deception.md) |

---

## Distribuição por Nível

| Nível | Quantidade | Labs |
|-------|-----------|------|
| Practitioner | 10 | 01, 02, 03, 04, 05, 06, 07, 08, 09, 10, 15 |
| Expert | 6 | 11, 12, 13, 14, 16, 17 |

*(Nota: lab 15 é Practitioner, elevando o total de Practitioner para 11 — total 17 labs)*

---

## Distribuição por Tipo de Vulnerabilidade

| Tipo | Descrição | Labs |
|------|-----------|------|
| **CL.TE** | Front-end usa Content-Length, back-end usa Transfer-Encoding | 01, 04, 06, 08, 09, 10, 16, 17 |
| **TE.CL** | Front-end usa Transfer-Encoding, back-end usa Content-Length | 02, 05, 07 |
| **TE.TE** | Ambos suportam TE, um ignora via ofuscação | 03 |
| **H2.TE** | HTTP/2 front-end com TE injetado, downgrade para HTTP/1.1 | 11 |
| **H2.CL** | HTTP/2 front-end com Content-Length: 0 injetado | 12 |
| **H2 + CRLF** | CRLF injection em headers HTTP/2 para injetar TE | 13, 14 |
| **CL.0** | Back-end ignora Content-Length em endpoints estáticos | 15 |

---

## Referência Rápida de Configuração do Burp Suite

| Cenário | Configuração |
|---------|-------------|
| CL.TE básico | Update Content-Length **habilitado**, HTTP/1 |
| TE.CL básico | Update Content-Length **desabilitado**, HTTP/1 |
| HTTP/2 smuggling | Protocolo HTTP/2 no Inspector, headers via Inspector |
| CRLF injection | Shift+Enter no campo valor do header no Inspector |
| CL.0 | Grupo de requests, "Send group in sequence (single connection)" |
| Differential responses | Duas conexões TCP separadas, envio imediato |

---

## Links PortSwigger

- [Teoria: What is HTTP Request Smuggling?](https://portswigger.net/web-security/request-smuggling)
- [Finding HTTP Request Smuggling](https://portswigger.net/web-security/request-smuggling/finding)
- [Exploiting HTTP Request Smuggling](https://portswigger.net/web-security/request-smuggling/exploiting)
- [Advanced: HTTP/2 Request Smuggling](https://portswigger.net/web-security/request-smuggling/advanced)
- [Browser-Powered: CL.0](https://portswigger.net/web-security/request-smuggling/browser/cl-0)
- [Response Queue Poisoning](https://portswigger.net/web-security/request-smuggling/advanced/response-queue-poisoning)
