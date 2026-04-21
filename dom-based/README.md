# DOM-based Vulnerabilities

Exploits e soluções dos labs de vulnerabilidades DOM-based da PortSwigger Web Security Academy.

> Referência: https://portswigger.net/web-security/dom-based

---

## Índice de Labs

| # | Arquivo | Nome | Nível |
|---|---------|------|-------|
| 01 | [lab-01-web-messages-postmessage.md](lab-01-web-messages-postmessage.md) | DOM XSS via Web Messages (postMessage) | Apprentice |
| 02 | [lab-02-web-messages-javascript-url.md](lab-02-web-messages-javascript-url.md) | DOM XSS via Web Messages e JavaScript URL | Practitioner |
| 03 | [lab-03-web-messages-json-parse.md](lab-03-web-messages-json-parse.md) | DOM XSS via Web Messages e JSON.parse | Practitioner |
| 04 | [lab-04-open-redirection.md](lab-04-open-redirection.md) | DOM-based Open Redirection | Apprentice |
| 05 | [lab-05-cookie-manipulation.md](lab-05-cookie-manipulation.md) | DOM-based Cookie Manipulation | Practitioner |
| 06 | [lab-06-document-write-location-search.md](lab-06-document-write-location-search.md) | DOM XSS via document.write com location.search | Apprentice |
| 07 | [lab-07-dom-clobbering.md](lab-07-dom-clobbering.md) | DOM Clobbering para Bypass de Filtros HTML | Expert |

---

## Resumo das Técnicas

| Source | Sink | Labs |
|--------|------|------|
| `postMessage` (sem validação de origem) | `innerHTML` | 01 |
| `postMessage` com verificação `indexOf` fraca | `location.href` | 02 |
| `postMessage` com JSON.parse | `iframe.src` | 03 |
| `location.search` (`?url=`) | `element.href` | 04 |
| `window.location.href` | `document.cookie` + `document.write` | 05 |
| `location.search` (`?search=`) | `document.write` | 06 |
| Elemento HTML com `id` | `window.variavel` + `script.src` | 07 |

---

## Conceito Central: Taint Flow

```
SOURCE  →  (código sem sanitização)  →  SINK
location.search                          document.write()
location.hash                            innerHTML
postMessage data                         location.href
document.cookie                          eval()
```
