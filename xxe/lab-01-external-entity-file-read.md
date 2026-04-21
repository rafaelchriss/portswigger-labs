# Lab 01 — Exploiting XXE using external entities to retrieve files

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files
**Categoria:** XXE

## Objetivo
Ler o conteúdo de `/etc/passwd` via campo `productId` da requisição de verificação de estoque.

## Vulnerabilidade
O endpoint `POST /product/stock` processa XML enviado pelo cliente usando um parser que tem suporte a entidades externas habilitado. Qualquer entidade declarada no DOCTYPE é resolvida pelo parser antes de entregar o valor à aplicação.

## Passos para resolver
1. Abrir a funcionalidade de verificação de estoque de qualquer produto.
2. Interceptar a requisição `POST /product/stock` com o Burp Suite.
3. Substituir o corpo XML pelo payload abaixo.
4. Enviar a requisição e ler o conteúdo de `/etc/passwd` na resposta.

## Payload
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
<stockCheck>
    <productId>&xxe;</productId>
    <storeId>1</storeId>
</stockCheck>
```

## Por que funciona
O parser XML expande `&xxe;` antes de entregar o valor à aplicação. Como a entidade aponta para `file:///etc/passwd`, o parser lê o arquivo do disco e substitui o marcador pelo conteúdo. A aplicação então retorna esse conteúdo na resposta HTTP (ex.: `root:x:0:0:root:/root:/bin/bash`), tornando a exfiltração direta.
