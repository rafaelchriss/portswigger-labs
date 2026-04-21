# Lab 03 — DOM XSS in document.write sink using source location.search

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink  
**Categoria:** XSS

## Objetivo
Executar `alert()` via DOM XSS usando `document.write` como sink.

## Vulnerabilidade
A funcionalidade de rastreamento de busca usa JavaScript para escrever a query no DOM via `document.write()`. O parâmetro `search` da URL (source: `location.search`) é inserido diretamente na string passada ao `document.write` sem nenhuma sanitização, permitindo fechar o atributo `src` e injetar HTML arbitrário.

```javascript
function trackSearch(query) {
  document.write('<img src="/resources/images/tracker.gif?searchTerms=' + query + '">');
}
var query = (new URLSearchParams(window.location.search)).get('search');
if (query) { trackSearch(query); }
```

## Passos para resolver
1. Acesse o blog e use a busca normalmente
2. Inspecione o código-fonte da página e observe a tag `<img>` gerada por `document.write`
3. Perceba que o parâmetro `search` da URL é inserido diretamente na string
4. Injete um payload que feche o atributo `src` e o elemento `<img>`, depois adicione código malicioso

## Payload
```
"><script>alert(1)</script>
```

## Por que funciona
O payload fecha o atributo `src` com `"`, fecha a tag `<img>` com `>`, e insere um novo elemento `<script>`. A string resultante do `document.write` fica:
```html
<img src="/resources/images/tracker.gif?searchTerms="><script>alert(1)</script>">
```
O navegador processa o HTML e executa o bloco `<script>`. O ataque ocorre inteiramente no lado cliente — o servidor não vê nem processa o payload malicioso.
