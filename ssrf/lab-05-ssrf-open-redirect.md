# Lab 05 — SSRF with filter bypass via open redirection

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection
**Categoria:** SSRF

## Objetivo
Usar uma vulnerabilidade de open redirect existente no site para contornar a validação de URL e acessar um serviço interno em `192.168.0.x:8080`.

## Vulnerabilidade
O filtro valida que `stockApi` é uma URL relativa ou pertence ao domínio permitido. Um endpoint de open redirect no mesmo domínio pode ser usado como proxy: a validação aceita a URL relativa, o servidor segue o redirecionamento e atinge o backend interno.

## Passos para resolver
1. Identificar o endpoint de open redirect: `GET /product/nextProduct?path=http://qualquer-url`.
2. Confirmar que o endpoint redireciona para a URL em `path`.
3. Construir o payload usando o endpoint como intermediário.
4. Usar Burp Intruder para descobrir o IP correto se necessário (varrer `192.168.0.1–255`).

## Payload
```
stockApi=/product/nextProduct?path=http://192.168.0.12:8080/admin/delete?username=carlos
```

## Por que funciona
O fluxo de execução é:
1. A aplicação valida `/product/nextProduct?path=...` como URL relativa ao domínio atual — passa na validação.
2. O servidor faz `GET /product/nextProduct?path=http://192.168.0.12:8080/admin/delete?username=carlos`.
3. O endpoint de "próximo produto" redireciona (HTTP 302) para o valor de `path`.
4. O servidor segue o redirect automaticamente e atinge `http://192.168.0.12:8080/admin/delete?username=carlos`.
5. O serviço interno confia na requisição por vir da rede interna e executa a ação.
