# Lab 25 — Reflected XSS with event handlers and href attributes blocked

**Nível:** Expert  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-event-handlers-and-href-attributes-blocked  
**Categoria:** XSS

## Objetivo
Injetar um vetor que, quando clicado, chame `alert()` — sem usar event handlers ou atributo `href`. O vetor deve conter a palavra "Click".

## Vulnerabilidade
O WAF bloqueia todos os event handlers (`onclick`, `onmouseover`, `onfocus`, etc.) e o atributo `href`. Porém, permite algumas tags SVG e o elemento `<animate>`. O elemento `<animate>` do SVG pode animar atributos de outros elementos — incluindo o atributo `href` de um elemento `<a>` SVG — sem que o atributo `href` seja escrito diretamente no HTML.

## Passos para resolver
1. Confirme que event handlers e `href` estão bloqueados
2. Teste tags SVG — `<svg>`, `<a>`, `<animate>`, `<text>` são permitidas
3. Use `<animate>` com `attributeName=href` para definir o `href` de forma indireta
4. Adicione texto clicável com a tag `<text>`

## Payload
```
<svg><a><animate attributeName=href values=javascript:alert(1) /><text x=20 y=20>Click me</text></a></svg>
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search=<svg><a><animate attributeName=href values=javascript:alert(1) /><text x=20 y=20>Click me</text></a></svg>
```

## Por que funciona
- `<svg><a>` cria um link dentro de SVG — o WAF não bloqueia `<a>` sem atributo `href`
- `<animate attributeName=href values=javascript:alert(1)>` instrui o navegador a animar o atributo `href` do elemento pai (`<a>`), definindo seu valor como `javascript:alert(1)` — sem escrever `href` diretamente no HTML
- `<text>` cria o texto clicável visível ("Click me"), atendendo ao requisito do lab
- Quando o usuário clica no link, o `href` animado executa o JavaScript
- O WAF não detecta o `href` injetado porque ele é definido via `attributeName` no `<animate>`, não diretamente
