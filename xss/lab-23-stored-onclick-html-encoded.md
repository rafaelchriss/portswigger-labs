# Lab 23 — Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped  
**Categoria:** XSS

## Objetivo
Submeter um comentário que execute `alert()` quando o nome do autor é clicado.

## Vulnerabilidade
O campo "Website" dos comentários é inserido em um atributo `onclick` de um elemento âncora. Proteções ativas: `<` e `>` codificados, `"` codificado, `'` escapada com `\`, `\` escapada com `\\`. O campo precisa começar com `http://` ou `https://` (validação de URL). Porém, o navegador decodifica HTML entities antes de executar JavaScript em atributos de evento, e `&apos;` não é filtrada.

```html
<a id="author" href="WEBSITE" onclick="var tracker={track(){}};tracker.track('WEBSITE');">Nome</a>
```

## Passos para resolver
1. Acesse qualquer post do blog
2. Vá à seção de comentários
3. Preencha o campo **Website** com o payload (outros campos com valores válidos)
4. Submeta o comentário
5. Visualize o post e clique no nome do autor para disparar o alert

## Payload
```
http://foo?&apos;-alert(1)-&apos;
```

## Por que funciona
O campo começa com `http://foo` para passar a validação de URL. O `?` inicia os query params, onde o restante do payload é inserido como parte da URL (não filtrado). O HTML resultante:
```html
<a onclick="var tracker={track(){}};tracker.track('http://foo?&apos;-alert(1)-&apos;');">
```
O navegador decodifica `&apos;` para `'` antes de executar o JavaScript:
```javascript
tracker.track('http://foo?'-alert(1)-'');
```
A `'` após `?` fecha a string, `-alert(1)-` executa o alert como operação aritmética, e a última `'` abre uma nova string. O alert é disparado ao clicar no nome do autor.
