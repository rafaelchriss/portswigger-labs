# Lab 02 — Web Cache Poisoning with an Unkeyed Cookie

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-an-unkeyed-cookie  
**Categoria:** Web Cache Poisoning

## Objetivo
Executar `alert(1)` explorando um cookie não incluído na cache key.

## Vulnerabilidade
O valor do cookie `fehost` é refletido diretamente na resposta dentro de uma string JavaScript sem sanitização adequada, mas não faz parte da cache key. Isso permite injetar código JavaScript que será cacheado e servido a outros usuários.

## Passos para resolver
1. Navegue até a página inicial com o Burp Proxy ativo
2. Envie a requisição `GET /` para o Repeater
3. Adicione cache-buster: `GET /?cb=1`
4. Observe o cookie `fehost` sendo enviado na requisição
5. Observe que o valor do cookie é refletido na resposta dentro de uma string JavaScript
6. Modifique o valor do cookie para quebrar a string e injetar XSS: `Cookie: fehost="-alert(1)-"`
7. Verifique que o payload é refletido na resposta
8. Remova o cache-buster e reenvie repetidamente até `X-Cache: hit`

## Payload
```http
GET / HTTP/1.1
Host: LAB-ID.web-security-academy.net
Cookie: fehost="-alert(1)-"

```

## Por que funciona
O cache exclui o cookie `fehost` da cache key, armazenando a resposta como se fosse genérica para todos os usuários. O servidor, porém, reflete o valor do cookie no JavaScript da página sem escapar. A injeção `"-alert(1)-"` quebra a string JavaScript original e executa a função `alert(1)`. Quando outro usuário acessa a rota, o cache serve a resposta envenenada:

```javascript
// Antes (original):
var host = 'prod-cache.example.com';
// Após envenenamento:
var host = '"-alert(1)-"';
```
