# Lab 01 — Basic SSRF against the local server

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost
**Categoria:** SSRF

## Objetivo
Acessar o painel admin em `localhost/admin` e deletar o usuário `carlos` usando o parâmetro `stockApi`.

## Vulnerabilidade
O parâmetro `stockApi` na requisição de verificação de estoque aceita URLs e o servidor realiza a requisição HTTP especificada. Requisições originadas do próprio servidor (`localhost`) são tratadas como confiáveis pela aplicação de administração, sem autenticação.

## Passos para resolver
1. Interceptar a requisição `POST /product/stock` com o Burp Suite.
2. Localizar o parâmetro `stockApi` no corpo da requisição.
3. Substituir o valor pelo Passo 1 para acessar o painel admin e identificar o endpoint de deleção.
4. Usar o Passo 2 para deletar o usuário `carlos`.

## Payload

**Passo 1 — Acessar o painel admin:**
```
stockApi=http://localhost/admin
```

**Passo 2 — Deletar o usuário:**
```
stockApi=http://localhost/admin/delete?username=carlos
```

## Por que funciona
Muitas aplicações implementam controle de acesso baseado em IP: requisições vindas de `localhost` são tratadas como internas e confiáveis, dispensando autenticação. O atacante usa o servidor como proxy para si mesmo — o servidor faz a requisição HTTP para `localhost/admin` usando sua própria pilha de rede, e a aplicação de admin acredita que é uma requisição interna legítima.
