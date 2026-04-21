# Web Cache Poisoning — Índice de Labs

**Total:** 13 labs | **Categorias:** Falhas de Design e Implementação

Web Cache Poisoning explora a diferença entre o que o cache usa como chave (cache key) e o que o servidor realmente processa (unkeyed inputs). O atacante envenena o cache para que respostas maliciosas sejam servidas a outros usuários.

**Metodologia:**
1. Identificar unkeyed inputs (Param Miner)
2. Elicitar resposta prejudicial
3. Cachear a resposta (remover cache-buster, aguardar `X-Cache: hit`)

---

| # | Arquivo | Nome | Nível | Técnica |
|---|---------|------|-------|---------|
| 01 | [lab-01-unkeyed-header.md](lab-01-unkeyed-header.md) | Web Cache Poisoning with an Unkeyed Header | Apprentice | X-Forwarded-Host → XSS via script import |
| 02 | [lab-02-unkeyed-cookie.md](lab-02-unkeyed-cookie.md) | Web Cache Poisoning with an Unkeyed Cookie | Apprentice | Cookie fehost refletido em JS → XSS |
| 03 | [lab-03-multiple-headers.md](lab-03-multiple-headers.md) | Web Cache Poisoning with Multiple Headers | Practitioner | X-Forwarded-Scheme + X-Forwarded-Host combinados |
| 04 | [lab-04-unknown-header.md](lab-04-unknown-header.md) | Targeted Web Cache Poisoning Using an Unknown Header | Practitioner | X-Host + Vary User-Agent para ataque direcionado |
| 05 | [lab-05-unkeyed-query-string.md](lab-05-unkeyed-query-string.md) | Web Cache Poisoning via an Unkeyed Query String | Practitioner | Query string inteira excluída da cache key |
| 06 | [lab-06-unkeyed-query-parameter.md](lab-06-unkeyed-query-parameter.md) | Web Cache Poisoning via an Unkeyed Query Parameter | Practitioner | Parâmetro utm_content excluído da cache key |
| 07 | [lab-07-parameter-cloaking.md](lab-07-parameter-cloaking.md) | Parameter Cloaking | Practitioner | Separador `;` do Rails para esconder parâmetro |
| 08 | [lab-08-fat-get-request.md](lab-08-fat-get-request.md) | Web Cache Poisoning via a Fat GET Request | Practitioner | Corpo em requisição GET sobrescreve query string |
| 09 | [lab-09-url-normalization.md](lab-09-url-normalization.md) | URL Normalization | Practitioner | Cache normaliza URL, entrega XSS sem encoding |
| 10 | [lab-10-dom-vulnerability-strict-cache.md](lab-10-dom-vulnerability-strict-cache.md) | DOM Vulnerability via Strict Cache | Expert | X-Forwarded-Host → JSON malicioso → DOM XSS |
| 11 | [lab-11-combining-vulnerabilities.md](lab-11-combining-vulnerabilities.md) | Combining Web Cache Poisoning Vulnerabilities | Expert | X-Forwarded-Host + X-Original-URL encadeados |
| 12 | [lab-12-cache-key-injection.md](lab-12-cache-key-injection.md) | Cache Key Injection | Expert | Injeção CRLF na construção da cache key |
| 13 | [lab-13-internal-cache-poisoning.md](lab-13-internal-cache-poisoning.md) | Internal Cache Poisoning | Expert | Envenenamento de cache interno independente do CDN |

---

**Ferramentas:** Burp Suite, Param Miner (extensão), Burp Repeater/Intruder  
**Headers-chave:** `X-Forwarded-Host`, `X-Forwarded-Scheme`, `X-Host`, `X-Original-URL`  
**Indicadores:** `X-Cache: hit` / `X-Cache: miss`
