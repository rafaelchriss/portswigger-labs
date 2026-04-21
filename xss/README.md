# PortSwigger Web Security Academy — XSS Labs

Writeups detalhados de todos os 30 labs de Cross-Site Scripting (XSS) da PortSwigger Web Security Academy.

## Índice de Labs

| # | Nome | Nível | Arquivo |
|---|------|-------|---------|
| 01 | Reflected XSS into HTML context with nothing encoded | Apprentice | [lab-01-reflected-html.md](lab-01-reflected-html.md) |
| 02 | Stored XSS into HTML context with nothing encoded | Apprentice | [lab-02-stored-html.md](lab-02-stored-html.md) |
| 03 | DOM XSS in document.write sink using source location.search | Apprentice | [lab-03-dom-docwrite-search.md](lab-03-dom-docwrite-search.md) |
| 04 | DOM XSS in innerHTML sink using source location.search | Apprentice | [lab-04-dom-innerhtml-search.md](lab-04-dom-innerhtml-search.md) |
| 05 | DOM XSS in jQuery anchor href attribute sink using location.search source | Apprentice | [lab-05-dom-jquery-href.md](lab-05-dom-jquery-href.md) |
| 06 | DOM XSS in jQuery selector sink using a hashchange event | Apprentice | [lab-06-dom-jquery-hashchange.md](lab-06-dom-jquery-hashchange.md) |
| 07 | Reflected XSS into attribute with angle brackets HTML-encoded | Apprentice | [lab-07-reflected-attribute-angle-brackets.md](lab-07-reflected-attribute-angle-brackets.md) |
| 08 | Stored XSS into anchor href attribute with double quotes HTML-encoded | Apprentice | [lab-08-stored-href-double-quotes.md](lab-08-stored-href-double-quotes.md) |
| 09 | Reflected XSS into a JavaScript string with angle brackets HTML encoded | Apprentice | [lab-09-reflected-js-string-angle-brackets.md](lab-09-reflected-js-string-angle-brackets.md) |
| 10 | DOM XSS in document.write sink using source location.search inside a select element | Practitioner | [lab-10-dom-docwrite-select.md](lab-10-dom-docwrite-select.md) |
| 11 | DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded | Practitioner | [lab-11-dom-angularjs-expression.md](lab-11-dom-angularjs-expression.md) |
| 12 | Reflected DOM XSS | Practitioner | [lab-12-reflected-dom-xss.md](lab-12-reflected-dom-xss.md) |
| 13 | Stored DOM XSS | Practitioner | [lab-13-stored-dom-xss.md](lab-13-stored-dom-xss.md) |
| 14 | Exploiting cross-site scripting to steal cookies | Practitioner | [lab-14-steal-cookies.md](lab-14-steal-cookies.md) |
| 15 | Exploiting cross-site scripting to capture passwords | Practitioner | [lab-15-capture-passwords.md](lab-15-capture-passwords.md) |
| 16 | Exploiting XSS to perform CSRF | Practitioner | [lab-16-xss-csrf.md](lab-16-xss-csrf.md) |
| 17 | Reflected XSS into HTML context with most tags and attributes blocked | Practitioner | [lab-17-reflected-waf-most-tags-blocked.md](lab-17-reflected-waf-most-tags-blocked.md) |
| 18 | Reflected XSS into HTML context with all tags blocked except custom ones | Practitioner | [lab-18-reflected-custom-tags.md](lab-18-reflected-custom-tags.md) |
| 19 | Reflected XSS with some SVG markup allowed | Practitioner | [lab-19-reflected-svg-allowed.md](lab-19-reflected-svg-allowed.md) |
| 20 | Reflected XSS in canonical link tag | Practitioner | [lab-20-reflected-canonical-link.md](lab-20-reflected-canonical-link.md) |
| 21 | Reflected XSS into a JavaScript string with single quote and backslash escaped | Practitioner | [lab-21-reflected-js-string-backslash-escaped.md](lab-21-reflected-js-string-backslash-escaped.md) |
| 22 | Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped | Practitioner | [lab-22-reflected-js-string-html-encoded-single-escaped.md](lab-22-reflected-js-string-html-encoded-single-escaped.md) |
| 23 | Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped | Practitioner | [lab-23-stored-onclick-html-encoded.md](lab-23-stored-onclick-html-encoded.md) |
| 24 | Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped | Practitioner | [lab-24-reflected-template-literal.md](lab-24-reflected-template-literal.md) |
| 25 | Reflected XSS with event handlers and href attributes blocked | Expert | [lab-25-reflected-event-handlers-href-blocked.md](lab-25-reflected-event-handlers-href-blocked.md) |
| 26 | Reflected XSS in a JavaScript URL with some characters blocked | Expert | [lab-26-reflected-js-url-chars-blocked.md](lab-26-reflected-js-url-chars-blocked.md) |
| 27 | Reflected XSS with AngularJS sandbox escape without strings | Expert | [lab-27-angularjs-sandbox-escape-no-strings.md](lab-27-angularjs-sandbox-escape-no-strings.md) |
| 28 | Reflected XSS with AngularJS sandbox escape and CSP | Expert | [lab-28-angularjs-sandbox-csp.md](lab-28-angularjs-sandbox-csp.md) |
| 29 | Reflected XSS protected by very strict CSP, with dangling markup attack | Expert | [lab-29-csp-dangling-markup.md](lab-29-csp-dangling-markup.md) |
| 30 | Reflected XSS protected by CSP, with CSP bypass | Expert | [lab-30-csp-bypass.md](lab-30-csp-bypass.md) |

## Distribuição por nível

| Nível | Quantidade | Labs |
|-------|-----------|------|
| Apprentice | 9 | 01–09 |
| Practitioner | 15 | 10–24 |
| Expert | 6 | 25–30 |

## Categorias cobertas

- **Reflected XSS** — contexto HTML, atributo, JavaScript, URL, template literal, canonical link
- **Stored XSS** — comentários em blogs, href, onclick, DOM via innerHTML
- **DOM-based XSS** — document.write, innerHTML, jQuery (href e selector), AngularJS, eval
- **Exploração** — roubo de cookies, captura de senhas, CSRF via XSS
- **Bypass de WAF** — enumeração de tags/eventos, tags SVG, tags customizadas
- **CSP Bypass** — policy injection, dangling markup attack, AngularJS + CSP
- **AngularJS CSTI** — sandbox escape com e sem strings, com e sem CSP
