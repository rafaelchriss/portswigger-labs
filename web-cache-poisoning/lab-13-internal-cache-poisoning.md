# Lab 13 — Internal Cache Poisoning

**Nível:** Expert  
**URL:** https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-internal  
**Categoria:** Web Cache Poisoning

## Objetivo
Envenenas um cache interno (integrado à aplicação) que opera independentemente do cache CDN externo.

## Vulnerabilidade
Algumas aplicações possuem caches internos que podem ser envenenados separadamente do cache externo. O cache interno opera com lógica diferente e pode ser afetado por headers que o cache CDN externo ignora ou processa de forma diferente. Isso permite ataques direcionados a usuários específicos sem interferir no cache CDN.

## Passos para resolver
1. Identifique a presença de um cache interno analisando headers de resposta incomuns
2. Descubra que o cache interno usa uma lógica diferente do cache externo
3. Injete payload via header unkeyed que afeta o cache interno
4. O envenenamento persiste no cache interno independentemente do cache CDN
5. Usuários autenticados que acessam o recurso recebem a resposta envenenada do cache interno

## Payload
```http
GET / HTTP/1.1
Host: LAB-ID.web-security-academy.net
X-Forwarded-Host: EXPLOIT-SERVER-ID.exploit-server.net

```

## Por que funciona
O cache interno da aplicação tem critérios de cacheamento e cache key diferentes do cache CDN externo. Headers como `X-Forwarded-Host` podem ser processados pelo cache interno mas ignorados pelo externo, ou vice-versa. Ao envenenas o cache interno, as respostas maliciosas são servidas diretamente pela aplicação para usuários autenticados que acessam recursos específicos, contornando proteções presentes no cache CDN.
