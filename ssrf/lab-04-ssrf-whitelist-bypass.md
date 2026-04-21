# Lab 04 — SSRF with whitelist-based input filter

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/ssrf/lab-ssrf-with-whitelist-filter
**Categoria:** SSRF

## Objetivo
Contornar filtro que só aceita URLs do domínio `stock.weliketoshop.net` para deletar o usuário `carlos`.

## Vulnerabilidade
Parsers de URL interpretam componentes como credenciais e fragmentos de formas que diferem do parser de validação. Explorar essas discrepâncias permite construir uma URL que passa no whitelist mas é resolvida para um destino diferente.

## Passos para resolver
1. Confirmar que apenas URLs com `stock.weliketoshop.net` são aceitas.
2. Testar a inserção de credenciais na URL com `@` para ver como o parser se comporta.
3. Adicionar double encoding no `#` para confundir os parsers.
4. Construir o payload final que passa na validação mas resolve para `localhost`.

## Payload

**Bypass usando credenciais embutidas + double encoding de `#`:**
```
stockApi=http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos
```

## Por que funciona
A URL `http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos` funciona assim:

- `%2523` é o `#` com double URL encoding: `%23` → `#`, então `%2523` → `%23` na primeira decodificação (o parser de validação para aqui).
- O parser de validação interpreta `stock.weliketoshop.net` como host (passa no whitelist).
- O parser de requisição decodifica novamente: `%23` → `#`, tornando a URL `http://localhost:80#@stock.weliketoshop.net/admin/...`
- Agora `localhost:80` é o host, e `#@stock.weliketoshop.net/admin/...` é o fragmento (ignorado pelo servidor HTTP).
- A requisição vai para `localhost:80/admin/delete?username=carlos`.
