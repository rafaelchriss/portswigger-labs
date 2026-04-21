# Lab 06 — Web Cache Poisoning via an Unkeyed Query Parameter

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-param  
**Categoria:** Web Cache Poisoning

## Objetivo
Executar `alert(1)` explorando um parâmetro específico excluído da cache key.

## Vulnerabilidade
Diferente do lab anterior (onde toda a query string é excluída), aqui apenas parâmetros específicos de rastreamento (`utm_content`) são excluídos da cache key. O parâmetro é refletido na resposta sem sanitização.

## Passos para resolver
1. Carregue a página inicial e analise a resposta
2. Use Param Miner para identificar parâmetros não-keyed: clique direito > "Guess parameters"
3. Identifique que `utm_content` não está incluído na cache key
4. Injete payload XSS via `utm_content`: `GET /?utm_content='/><script>alert(1)</script>`
5. Confirme reflexão sem encoding na resposta
6. Use `Origin` como cache buster inicialmente para confirmar; depois remova
7. Reenvie sem o cache buster até `X-Cache: hit`

## Payload
```http
GET /?utm_content='/><script>alert(1)</script> HTTP/1.1
Host: LAB-ID.web-security-academy.net

```

## Por que funciona
Parâmetros de rastreamento como `utm_content`, `utm_source`, `utm_medium` são comumente excluídos da cache key por serem usados apenas para analytics. O cache armazena a resposta com base nos outros parâmetros da URL. O servidor, porém, ainda reflete o valor de `utm_content` na resposta HTML, permitindo injeção de script que será servido a todos os usuários que acessarem a mesma URL base.
