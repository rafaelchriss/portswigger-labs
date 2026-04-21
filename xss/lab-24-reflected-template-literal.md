# Lab 24 — Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped  
**Categoria:** XSS

## Objetivo
Executar `alert()` dentro de um template literal JavaScript onde múltiplos caracteres especiais são escapados.

## Vulnerabilidade
O input é inserido dentro de uma template literal (backtick string) em JavaScript. As seguintes proteções estão ativas: `<` e `>` escapados, `'` escapada, `"` escapada, `\` escapada, `` ` `` (backtick) escapado. Porém, os caracteres `$`, `{` e `}` — que formam a sintaxe de interpolação de template literals `${}` — não estão filtrados.

```javascript
var message = `Você pesquisou por: PAYLOAD`;
```

## Passos para resolver
1. Acesse a busca e pesquise qualquer coisa
2. Veja o código-fonte e identifique que o input está dentro de uma template literal (backticks)
3. Confirme que os caracteres especiais estão todos escapados
4. Observe que `$`, `{` e `}` não são filtrados
5. Injete a sintaxe de interpolação de template literal

## Payload
```
${alert(1)}
```

## Por que funciona
Template literals em JavaScript suportam expressões embutidas via `${...}`. Quando o JavaScript encontra `${...}` dentro de uma template literal, avalia a expressão dentro das chaves. O resultado no código:
```javascript
var message = `Você pesquisou por: ${alert(1)}`;
```
Ao executar, `${alert(1)}` é avaliado como expressão JavaScript, chamando `alert(1)`. A proteção codificou todos os caracteres que permitiriam sair da template literal ou inserir tags HTML, mas esqueceu que `${}` funciona dentro dela sem precisar escapar.
