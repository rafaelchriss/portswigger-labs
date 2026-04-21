# Lab 12 — Reflected DOM XSS

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-reflected  
**Categoria:** XSS

## Objetivo
Executar `alert()` via XSS refletido baseado em DOM.

## Vulnerabilidade
O servidor processa dados da requisição e os ecoa na resposta como JSON. Um script da página lê esses dados da resposta via XHR e os processa com `eval()` de forma insegura. Diferente do DOM XSS puro — o dado passa pelo servidor antes de chegar ao JavaScript cliente.

```javascript
var xhr = new XMLHttpRequest();
xhr.onreadystatechange = function() {
  if (this.readyState == 4 && this.status == 200) {
    eval('var searchResultsObj = ' + this.responseText);
  }
};
xhr.open('GET', '/search-results?search=...', true);
xhr.send();
```

O servidor retorna algo como: `{"searchTerm":"PAYLOAD","results":[...]}`

## Passos para resolver
1. Acesse o blog e abra o Burp Proxy
2. Faça uma busca normal e observe a requisição para `/search-results`
3. Veja a resposta JSON do servidor — o termo de busca aparece no JSON sem codificação adequada
4. O JS usa `eval()` na resposta, então o payload precisa sair da string JSON e executar código

## Payload
```
\"-alert(1)}//
```

## Por que funciona
- `\"` fecha a string JSON do campo `searchTerm` (o `\` escapa a barra invertida no JSON, mas junto com `"` fecha a string)
- `-alert(1)` é avaliado como operação aritmética, mas `alert(1)` é chamado antes da subtração
- `}` fecha o objeto JSON
- `//` comenta o restante da linha, evitando erro de sintaxe no `eval()`

O resultado avaliado pelo `eval()` se torna código JavaScript válido que executa `alert(1)`.
