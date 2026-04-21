# Lab 04 — Client-Side Prototype Pollution em Bibliotecas de Terceiros

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/prototype-pollution/client-side/lab-client-side-prototype-pollution-via-third-party-apis  
**Categoria:** Prototype Pollution

## Objetivo
Usar o DOM Invader do Burp Suite para detectar automaticamente prototype pollution em código de bibliotecas de terceiros e explorar o gadget `hitCallback`.

## Vulnerabilidade
Bibliotecas de terceiros frequentemente implementam parsers de URL/hash com funções de mesclagem inseguras. A aplicação usa uma biblioteca que processa o fragmento de URL (`#hash`) e mescla os parâmetros em objetos internos sem sanitização. O gadget `hitCallback` é passado para `setTimeout()`, permitindo execução de código arbitrário.

## Passos para resolver
1. Abra o lab no navegador integrado do Burp Suite.
2. Ative o **DOM Invader**: clique no ícone da extensão e ative "Prototype pollution".
3. Recarregue a página. O DOM Invader escaneia automaticamente.
4. No painel DOM Invader, observe que foram encontrados **dois vetores** na propriedade `hash` (fragmento da URL).
5. Clique em **"Scan for gadgets"**. O scanner abre nova aba e procura gadgets exploráveis.
6. O gadget `hitCallback` é encontrado — leva ao sink `setTimeout()`.
7. Clique em **"Exploit"** para gerar a prova de conceito automática com `alert(1)`.

## Payload / Script
```
#__proto__[hitCallback]=alert%28document.cookie%29
```

URL completa:
```
https://[SEU-LAB-ID].web-security-academy.net/#__proto__[hitCallback]=alert%28document.cookie%29
```

## Por que funciona
O fragmento de URL (`#`) não é enviado ao servidor, sendo processado exclusivamente pelo JavaScript client-side. A biblioteca de terceiros parseia o hash e mescla os parâmetros em um objeto de configuração sem sanitizar `__proto__`. O gadget `hitCallback` é uma propriedade que a biblioteca passa diretamente para `setTimeout()` como callback — ao poluir `Object.prototype.hitCallback`, todos os objetos de configuração sem essa propriedade explícita a herdam, executando o código arbitrário no contexto da página.
