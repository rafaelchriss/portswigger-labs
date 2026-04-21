# Lab 05 — Web Cache Poisoning via an Unkeyed Query String

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query  
**Categoria:** Web Cache Poisoning

## Objetivo
Executar `alert(1)` explorando uma query string não incluída na cache key.

## Vulnerabilidade
O cache exclui toda a query string da cache key. Parâmetros na query string são refletidos na resposta sem sanitização. Isso permite injetar um payload XSS que será cacheado e entregue a todos os usuários que acessarem o caminho base.

## Passos para resolver
1. Carregue a página inicial e envie para o Repeater
2. Adicione um parâmetro arbitrário: `GET /?arbitrary=test` — observe que recebe cache miss e o parâmetro é refletido
3. Adicione `Origin: https://example.com` como cache buster (não altera a cache key mas força cache miss)
4. Injete o payload XSS na query string: `GET /?evil='/><script>alert(1)</script>`
5. Confirme que o payload aparece refletido na resposta sem encoding
6. Remova o header `Origin` para remover o cache buster
7. Reenvie repetidamente até `X-Cache: hit`

## Payload
```http
GET /?evil='/><script>alert(1)</script> HTTP/1.1
Host: LAB-ID.web-security-academy.net

```

## Por que funciona
O cache usa apenas o caminho base (`/`) como chave, ignorando completamente a query string. O servidor reflete os parâmetros da query string diretamente no HTML sem sanitização. Ao envenenas o cache sem cache-buster, todos os usuários que acessarem `/` — independentemente de qualquer parâmetro que usem — receberão a resposta com o script injetado.
