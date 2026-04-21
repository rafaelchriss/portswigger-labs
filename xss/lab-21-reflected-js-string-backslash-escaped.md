# Lab 21 — Reflected XSS into a JavaScript string with single quote and backslash escaped

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-single-quote-backslash-escaped  
**Categoria:** XSS

## Objetivo
Executar `alert()` saindo de uma string JavaScript onde aspas simples e barras invertidas são escapadas.

## Vulnerabilidade
O input é inserido em uma string JavaScript. A aplicação escapa `'` → `\'` e `\` → `\\`. Porém, a sequência de escape não impede o fechamento da tag `</script>`, pois o navegador parseia o HTML antes do JavaScript. Ao encontrar `</script>`, o parser HTML fecha o bloco de script, independentemente do contexto JavaScript.

```javascript
var searchTerms = 'PAYLOAD';
```

## Passos para resolver
1. Acesse a busca e pesquise qualquer coisa
2. Veja o código-fonte — o input está dentro de `var searchTerms = '...'`
3. Confirme que `'` é escapada para `\'` e `\` para `\\`
4. Use o fechamento de tag HTML que o parser de HTML processa antes do JavaScript

## Payload
```
</script><img src=x onerror=alert(1)>
```

## Por que funciona
A aplicação escapa aspas simples e barras invertidas, mas não codifica `<` e `>`. O navegador parseia o HTML em duas passagens: primeiro o HTML (encontrando `</script>` e fechando o bloco de script), depois executa o JavaScript. O resultado no HTML fica:

```html
<script>
var searchTerms = '</script><img src=x onerror=alert(1)>';
```

O parser HTML encontra `</script>` e fecha o bloco de script prematuramente, mesmo estando dentro de uma string JavaScript. O `<img src=x onerror=alert(1)>` fica como HTML puro e é renderizado — a imagem falha, disparando `onerror=alert(1)`.
