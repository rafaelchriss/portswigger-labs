# Lab 04 — DOM XSS in innerHTML sink using source location.search

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink  
**Categoria:** XSS

## Objetivo
Executar `alert()` via DOM XSS usando `innerHTML` como sink.

## Vulnerabilidade
O JavaScript da página usa `innerHTML` para exibir o resultado da busca, inserindo o valor de `location.search` diretamente no DOM sem sanitização.

```javascript
function doSearchQuery(query) {
  document.getElementById('searchMessage').innerHTML = 'Você pesquisou por: ' + query;
}
var query = (new URLSearchParams(window.location.search)).get('search');
if (query) { doSearchQuery(query); }
```

O `innerHTML` não executa tags `<script>` inseridas diretamente (proteção do navegador), mas executa event handlers em outros elementos como `<img>`.

## Passos para resolver
1. Acesse o blog e use a busca normalmente
2. Inspecione o elemento `#searchMessage` no DevTools
3. Observe que o valor é inserido via `innerHTML`
4. Como `<script>` não funciona via `innerHTML`, use um evento em outro elemento

## Payload
```
<img src=1 onerror=alert(1)>
```

## Por que funciona
A imagem com `src=1` tenta carregar um recurso que não existe (404), o que dispara o evento `onerror`. O handler `onerror=alert(1)` é então executado pelo navegador. O `innerHTML` aceita e renderiza o elemento `<img>` e seus atributos — incluindo event handlers — mesmo bloqueando `<script>` direto.
