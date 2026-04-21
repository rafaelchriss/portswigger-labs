# Lab 06 — DOM XSS in jQuery selector sink using a hashchange event

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event  
**Categoria:** XSS

## Objetivo
Entregar um exploit para a vítima que acione `print()` usando o servidor de exploit.

## Vulnerabilidade
A página inicial usa jQuery para rolar automaticamente até um post cujo título é passado via `location.hash`. O código usa `$(location.hash)` como seletor — em versões antigas do jQuery, quando o seletor começa com `<`, o jQuery trata a string como HTML e cria elementos DOM em vez de fazer seleção CSS.

```javascript
$(window).on('hashchange', function() {
  var element = $(location.hash);
  element[0].scrollIntoView();
});
```

O evento `hashchange` não pode ser acionado diretamente por uma URL visitada pela primeira vez, exigindo o uso de um iframe para acionar a mudança de hash após o carregamento.

## Passos para resolver
1. Acesse o servidor de exploit (link na interface do lab)
2. No campo "Body" do exploit server, insira o payload do iframe:
3. Clique em "Store" e depois em "Deliver exploit to victim"

## Payload
```html
<iframe src="https://[LAB-ID].web-security-academy.net/#" onload="this.src+='<img src=1 onerror=print()>'">
```

## Por que funciona
- O `iframe` carrega a página com hash vazio (`#`)
- Quando o iframe termina de carregar (`onload`), concatena `<img src=1 onerror=print()>` ao hash
- Isso muda o `location.hash`, disparando o evento `hashchange`
- O jQuery processa `$('<img src=1 onerror=print()>')`, criando o elemento e inserindo-o no DOM
- A imagem falha ao carregar, disparando `onerror=print()`
- O exploit é entregue à vítima via servidor de exploit, sem precisar de interação adicional
