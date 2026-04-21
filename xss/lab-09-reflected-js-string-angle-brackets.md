# Lab 09 — Reflected XSS into a JavaScript string with angle brackets HTML encoded

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded  
**Categoria:** XSS

## Objetivo
Executar `alert()` saindo de uma string JavaScript onde `<` e `>` são codificados.

## Vulnerabilidade
O input é inserido dentro de uma string JavaScript no código da página. Colchetes angulares são codificados como HTML entities, impedindo o fechamento do bloco `<script>` e inserção de novas tags. Porém, aspas simples não são filtradas, permitindo encerrar a string JavaScript e injetar código.

```javascript
var searchTerms = '[INPUT DO USUÁRIO]';
```

## Passos para resolver
1. Acesse a busca e pesquise qualquer coisa
2. Veja o código-fonte — o input está dentro de `var searchTerms = '...'`
3. `<script>` não funciona porque `<` e `>` são codificados
4. Injete um payload que feche a string e execute código JavaScript diretamente

## Payload
```
'-alert(1)-'
```

## Por que funciona
O resultado no código JavaScript fica:
```javascript
var searchTerms = ''-alert(1)-'';
```
A primeira `'` fecha a string existente. O operador `-` faz a subtração, mas JavaScript avalia `alert(1)` antes de realizar a operação, executando o alert. A última `'` fecha a nova string vazia que se iniciou com o `-'` final, mantendo a sintaxe válida. Alternativa mais limpa: `';alert(1)//` que comenta o restante da linha.
