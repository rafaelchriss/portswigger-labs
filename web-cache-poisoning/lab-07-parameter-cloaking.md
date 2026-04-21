# Lab 07 — Parameter Cloaking

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-param-cloaking  
**Categoria:** Web Cache Poisoning

## Objetivo
Explorar inconsistência de parsing entre cache e backend Rails para executar código arbitrário via callback envenenado.

## Vulnerabilidade
O framework Ruby on Rails usa `;` para separar parâmetros, tratando `;utm_content=x;callback=alert(1)` como parâmetros separados. O cache não entende essa sintaxe e ignora apenas `utm_content` como parâmetro não-keyed. O parâmetro `callback` define a função chamada no arquivo JavaScript `geolocate.js` — ao injetar `callback=alert(1)` dentro do valor de `utm_content`, o Rails o processa como parâmetro separado enquanto o cache o ignora.

## Passos para resolver
1. Envie requisição para `/js/geolocate.js?callback=setCountryCookie` no Repeater
2. Observe que a resposta chama a função especificada no parâmetro `callback`
3. Use Param Miner para identificar parâmetros não-keyed: descobre `utm_content`
4. Construa o payload de parameter cloaking — o Rails interpreta `;callback=alert(1)` dentro de `utm_content` como um parâmetro separado
5. O cache ignora `utm_content` mas o Rails usa `callback=alert(1)` como valor final
6. Reenvie sem cache buster até `X-Cache: hit`

## Payload
```http
GET /js/geolocate.js?callback=setCountryCookie&utm_content=foo;callback=alert(1) HTTP/1.1
Host: LAB-ID.web-security-academy.net

```

## Por que funciona
O cache key calculado é `/js/geolocate.js?callback=setCountryCookie` — o parâmetro `utm_content` é ignorado por ser não-keyed. O backend Rails, ao processar a query string, aplica sua regra de separação por `;` e extrai `callback=alert(1)` como parâmetro independente. Como o último valor de um parâmetro duplicado vence, `callback` assume o valor `alert(1)`. O cache armazena a resposta com `alert(1)` como se fosse a resposta legítima para `callback=setCountryCookie`.
