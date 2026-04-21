# Lab 08 — Web Cache Poisoning via a Fat GET Request

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-fat-get  
**Categoria:** Web Cache Poisoning

## Objetivo
Injetar payload no corpo de uma requisição GET para envenenar o cache com um callback malicioso.

## Vulnerabilidade
O servidor suporta "fat GET requests" — aceita um corpo em requisições GET. O parâmetro no corpo sobrescreve o da query string no backend (último valor vence), mas o cache usa apenas a query string como chave, ignorando o corpo da requisição.

## Passos para resolver
1. Envie `GET /js/geolocate.js?callback=setCountryCookie` para o Repeater
2. Observe que `callback` define a função chamada na resposta
3. Adicione um corpo à requisição GET com o mesmo parâmetro mas valor malicioso: `callback=alert(1)`
4. Adicione o header `Content-Type: application/x-www-form-urlencoded`
5. A cache key usa `callback=setCountryCookie` (da query string)
6. O backend usa `callback=alert(1)` (do corpo — o último valor vence)
7. Reenvie até `X-Cache: hit`

## Payload
```http
GET /js/geolocate.js?callback=setCountryCookie HTTP/1.1
Host: LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

callback=alert(1)
```

## Por que funciona
O cache constrói a cache key com base apenas na URL e headers relevantes — o corpo da requisição GET é completamente ignorado pelo cache, pois convencionalmente GET não tem corpo. O servidor backend, porém, processa o corpo e usa o valor de `callback` presente nele (que substitui o da query string). O cache então armazena uma resposta que chama `alert(1)` associada à cache key legítima de `setCountryCookie`, envenenando todos os usuários que acessam esse endpoint.
