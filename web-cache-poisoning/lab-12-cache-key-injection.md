# Lab 12 — Cache Key Injection

**Nível:** Expert  
**URL:** https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-cache-key-injection  
**Categoria:** Web Cache Poisoning

## Objetivo
Explorar falta de sanitização de entradas na construção da cache key para injetar separadores e criar entradas de cache maliciosas.

## Vulnerabilidade
Quando componentes da cache key não são devidamente sanitizados, um atacante pode injetar separadores (como CRLF `\r\n`) para manipular como a cache key é construída e armazenada. O parâmetro `lang` é incluído na cache key sem sanitização, permitindo injetar cabeçalhos adicionais que alteram a chave ou a resposta cacheada.

## Passos para resolver
1. Analise como a aplicação constrói cache keys (observe headers `Vary`)
2. Identifique que o valor do parâmetro `lang` é incluído na cache key sem sanitização
3. Injete um separador CRLF (`%0d%0a`) no parâmetro para quebrar a cache key
4. Isso cria uma entrada de cache com uma chave malformada que pode ser explorada
5. Encadeie com injeção de headers para envenenamento completo

## Payload
```http
GET /js/localize.js?lang=en%0d%0aX-Cache-Key:%20poisoned HTTP/1.1
Host: LAB-ID.web-security-academy.net

```

## Por que funciona
O valor do parâmetro `lang` é inserido diretamente na construção da cache key sem escapar caracteres de controle. Ao injetar `%0d%0a` (CRLF — Carriage Return + Line Feed), o atacante quebra o formato da cache key e pode inserir novos componentes como se fossem headers separados. Isso permite manipular qual versão da resposta é armazenada e para qual cache key, criando entradas maliciosas que serão servidas a usuários legítimos.
