# Lab 04 — DOM-based Open Redirection

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/dom-based/open-redirection/lab-dom-open-redirection
**Categoria:** DOM-based

## Objetivo

Explorar parâmetro `url` para redirecionar a vítima ao exploit server.

## Vulnerabilidade

A página de post de blog contém um link "Back to Blog" cujo `href` é construído dinamicamente a partir do parâmetro `url` na query string, com validação via regex fraca:

```javascript
// Código vulnerável
var url = /url=(https?:\/\/.+)/.exec(location.search);
if (url) {
  document.getElementById('backLink').href = url[1];
}
```

**A regex exige `https?://` mas não valida o domínio** — qualquer URL absoluta com o protocolo correto passa, incluindo URLs para domínios externos.

## Passos para resolver

1. Acessar um post de blog e inspecionar o link "Back to Blog" no código fonte
2. Identificar que `href` é construído a partir de `?url=`
3. Substituir o valor de `url` pelo exploit server e confirmar redirecionamento
4. Entregar a URL à vítima

## Exploit / Payload

```
https://SEU-LAB-ID.web-security-academy.net/post?postId=4&url=https://SEU-EXPLOIT-SERVER.exploit-server.net/
```

## Por que funciona

A regex `/url=(https?:\/\/.+)/` valida apenas que a URL começa com `http://` ou `https://` seguido de qualquer coisa — não impõe restrição sobre o domínio de destino. O código extrai o valor do parâmetro `url` e o atribui diretamente ao `href` do link "Back to Blog". Quando a vítima clica no link (ou é redirecionada automaticamente), o navegador segue para a URL do atacante. Este é um vetor clássico de phishing e redirecionamento para páginas maliciosas, especialmente eficaz porque a URL inicial parece legítima (pertence ao site real).
