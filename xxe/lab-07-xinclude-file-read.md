# Lab 07 — Exploiting XInclude to retrieve files

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/xxe/lab-xinclude-attack
**Categoria:** XXE

## Objetivo
Ler `/etc/passwd` em contexto onde o atacante não controla o DOCTYPE — apenas um campo dentro de um XML maior construído pelo servidor.

## Vulnerabilidade
A aplicação embute dados do usuário dentro de um XML construído pelo servidor, tornando impossível injetar um DOCTYPE malicioso. Porém, o parser suporta XInclude (padrão W3C para incluir documentos dentro de XML), que pode ser usado dentro do corpo do documento sem necessidade de DOCTYPE.

## Passos para resolver
1. Localizar o parâmetro `productId` na requisição `POST /product/stock`.
2. Substituir o valor por o payload XInclude abaixo.
3. O servidor embute o valor no XML e processa — o conteúdo de `/etc/passwd` aparece na resposta.

## Payload
```
<foo xmlns:xi="http://www.w3.org/2001/XInclude"><xi:include parse="text" href="file:///etc/passwd"/></foo>
```

**Requisição completa (URL-encoded):**
```
productId=<foo+xmlns:xi%3d"http://www.w3.org/2001/XInclude"><xi:include+parse%3d"text"+href%3d"file:///etc/passwd"/></foo>&storeId=1
```

## Por que funciona
XInclude é processado no corpo do documento XML, não no DOCTYPE. Ao injetar um elemento `<xi:include>` com o namespace correto, o parser resolve a inclusão lendo o arquivo local especificado em `href`. O atributo `parse="text"` é obrigatório: sem ele, o parser tenta interpretar `/etc/passwd` como XML e falha, pois o arquivo não é XML válido. Com `parse="text"`, o conteúdo é incluído literalmente como nó de texto.
