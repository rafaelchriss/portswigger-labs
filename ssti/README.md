# SSTI — Server-Side Template Injection

> Labs do PortSwigger Web Security Academy sobre SSTI.

## Índice

| # | Arquivo | Nome do Lab | Engine | Nível |
|---|---------|-------------|--------|-------|
| 01 | [lab-01-ssti-erb-ruby.md](lab-01-ssti-erb-ruby.md) | Basic server-side template injection | ERB (Ruby) | Apprentice |
| 02 | [lab-02-ssti-tornado-code-context.md](lab-02-ssti-tornado-code-context.md) | Basic server-side template injection (code context) | Tornado (Python) | Practitioner |
| 03 | [lab-03-ssti-freemarker-documentacao.md](lab-03-ssti-freemarker-documentacao.md) | Server-side template injection using documentation | Freemarker (Java) | Practitioner |
| 04 | [lab-04-ssti-handlebars-nodejs.md](lab-04-ssti-handlebars-nodejs.md) | SSTI in an unknown language with a documented exploit | Handlebars (Node.js) | Practitioner |
| 05 | [lab-05-ssti-django-secret-key.md](lab-05-ssti-django-secret-key.md) | SSTI with information disclosure via user-supplied objects | Django (Python) | Practitioner |
| 06 | [lab-06-ssti-freemarker-sandbox-bypass.md](lab-06-ssti-freemarker-sandbox-bypass.md) | SSTI in a sandboxed environment | Freemarker (Java) | Practitioner |
| 07 | [lab-07-ssti-twig-exploit-customizado.md](lab-07-ssti-twig-exploit-customizado.md) | SSTI with a custom exploit | Twig (PHP) | Expert |

## Tabela de Detecção por Engine

| Payload | Jinja2 | Twig | Freemarker | Velocity | Smarty | Handlebars | ERB |
|---------|--------|------|------------|----------|--------|------------|-----|
| `{{7*7}}` | 49 | 49 | literal | literal | literal | 49/erro | literal |
| `${7*7}` | literal | literal | 49 | 49 | literal | literal | literal |
| `<%= 7*7 %>` | literal | literal | literal | literal | literal | literal | 49 |
| `{7*7}` | literal | literal | literal | literal | 49 | literal | literal |
| `{{7*'7'}}` | 7777777 | 49 | erro | literal | literal | 49/erro | literal |

## Metodologia de Exploração

```
1. DETECTAR  → Fuzz string: ${{<%[%'"}}%\
2. IDENTIFICAR → Expressões matemáticas por engine
3. EXPLORAR → Listar variáveis e objetos do contexto
4. ESCALAR → RCE direto ou bypass de sandbox
5. EXFILTRAR → Ler arquivos, executar comandos, pivotar
```
