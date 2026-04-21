# Lab 22 — Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-double-quotes-encoded-single-quotes-escaped  
**Categoria:** XSS

## Objetivo
Executar `alert()` saindo de uma string JavaScript onde `<`, `>`, `"` são codificados e `'` é escapada com `\`.

## Vulnerabilidade
O input está dentro de um atributo HTML que contém código JavaScript (ex: `onclick`). Múltiplas proteções estão ativas: `<` e `>` codificados (impede fechar `</script>`), `"` codificado (impede quebrar o atributo), `'` escapada com `\` (impede fechar a string JS normalmente). Porém, o navegador decodifica HTML entities antes de executar JavaScript dentro de atributos, e `&apos;` (entity HTML para `'`) não é filtrada.

```html
<a href="#" onclick="var x='PAYLOAD'; doSomething(x);">
```

## Passos para resolver
1. Acesse a busca e pesquise qualquer coisa
2. Veja o código-fonte e identifique o contexto: string JavaScript dentro de atributo HTML (`onclick`)
3. Confirme que `<`, `>`, `"` são codificados e `'` é escapada
4. Use `&apos;` (HTML entity para aspas simples) para bypassar o escape

## Payload
```
&apos;-alert(1)-&apos;
```

## Por que funciona
O navegador decodifica HTML entities antes de executar JavaScript dentro de atributos de evento. O resultado no HTML:
```html
<a onclick="var x='&apos;-alert(1)-&apos;';">
```
O HTML parser decodifica `&apos;` para `'` antes de passar para o motor JavaScript, resultando em:
```javascript
var x = ''-alert(1)-'';
```
A primeira `'` fecha a string. O operador `-` força a avaliação de `alert(1)`. A última `'` abre uma nova string vazia. O alert é executado sem precisar de `<`, `>`, `"` ou `'` literal.
