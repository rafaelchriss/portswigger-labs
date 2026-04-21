# Lab 09 — URL Normalization

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-normalization  
**Categoria:** Web Cache Poisoning

## Objetivo
Explorar a normalização de URLs pelo cache para entregar XSS que o browser normalmente bloquearia.

## Vulnerabilidade
O browser URL-encoda caracteres especiais antes de enviar (`<` vira `%3C`), o que normalmente impede XSS refletido. Porém, o cache armazena a versão decodificada/normalizada da URL. Ao usar o Burp Repeater para enviar a requisição raw (sem encoding), o cache armazena a resposta com o script já decodificado e a serve para qualquer requisição com a mesma cache key — incluindo requisições vindas de browsers que normalmente encodariam a URL.

## Passos para resolver
1. No Repeater (não no browser), injete XSS diretamente no path: `GET /random</p><script>alert(1)</script><p>foo HTTP/1.1`
2. O cache normaliza o path e armazena a resposta com o script
3. Quando a vítima acessa a URL (mesmo que o browser envie encoding), o cache retorna a versão armazenada com o script decodificado
4. Reenvie repetidamente a requisição pelo Repeater até `X-Cache: hit`
5. Gere a URL para enviar à vítima (o importante é o cache key, não o encoding)

## Payload
```http
GET /random</p><script>alert(1)</script><p>foo HTTP/1.1
Host: LAB-ID.web-security-academy.net

```

## Por que funciona
O browser codifica `<` como `%3C`, mas o Repeater envia os caracteres raw. O cache normaliza o path (decodifica os caracteres especiais) antes de armazenar e antes de comparar com novas requisições. Isso significa que o cache considera `GET /random%3C/p%3E...` e `GET /random</p>...` como a mesma cache key. A resposta armazenada contém o HTML com o script não-encodado, e é entregue mesmo a browsers que enviariam a URL encodada.
