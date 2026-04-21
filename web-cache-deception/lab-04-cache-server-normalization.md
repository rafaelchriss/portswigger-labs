# Lab 04 — Exploiting Cache Server Normalization for Web Cache Deception

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-cache-server-normalization  
**Categoria:** Web Cache Deception

## Objetivo

Explorar o inverso do Lab 03: o cache normaliza a URL e aplica regra de cache, enquanto o servidor de origem não normaliza e serve os dados sensíveis do endpoint real.

## Vulnerabilidade

O cache normaliza a URL recebida (resolve `..` e `%2e%2e`) para determinar qual regra aplicar, encontra um caminho cacheável (ex.: `/static/test.js`) e faz cache. O servidor de origem, sem normalizar, interpreta a URL literal e pode rotear para o endpoint sensível, retornando dados autenticados que o cache então armazena.

## Passos para resolver

1. Faça login com `wiener:peter`
2. Teste URLs com path traversal que o cache pode normalizar:
   - `/my-account%2f%2e%2e%2fstatic/test.js`
   - Cache normaliza `%2e%2e` → `..` e resolve → aplica regra de `/static/`
   - Servidor não normaliza e interpreta a URL literal → pode rotear diferente
3. Identifique a combinação em que:
   - Cache faz cache (`X-Cache: hit` na segunda requisição)
   - Servidor retorna os dados sensíveis da conta
4. Use Burp Intruder para testar variações de encoding de path traversal
5. Entregue a URL manipulada para a vítima e acesse o cache

## Payload / Arquivo malicioso

URL para testar (o cache normaliza, o servidor não):

```
/my-account%2f%2e%2e%2fstatic/test.js
```

Variações de encoding de path traversal para Burp Intruder:

```
%2f%2e%2e%2f        (URL encoded /../)
%2f..%2f            (parcialmente encoded)
/%2e%2e/            (pontos encoded, barras literais)
/..%2f              (só a segunda barra encoded)
%252f%252e%252e%252f (double encoding)
```

Técnica de verificação:

```
# Primeira requisição
GET /my-account%2f%2e%2e%2fstatic/test.js
→ X-Cache: miss (primeira vez, servidor respondeu)

# Segunda requisição idêntica
GET /my-account%2f%2e%2e%2fstatic/test.js
→ X-Cache: hit (veio do cache — exploração funcionou)
```

## Por que funciona

É a discrepância inversa ao Lab 03. Aqui é o cache que normaliza, não o servidor. Ao normalizar `/my-account%2f%2e%2e%2fstatic/test.js`, o cache chega em `/static/test.js` — caminho coberto por sua regra de cache — e decide armazenar. Mas ao encaminhar a requisição original (não normalizada) ao servidor de origem, este interpreta a URL literalmente, possivelmente roteando para `/my-account` e retornando os dados sensíveis autenticados. A resposta sensível é então armazenada no cache e acessível por qualquer um.
