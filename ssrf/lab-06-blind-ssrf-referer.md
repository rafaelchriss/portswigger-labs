# Lab 06 — Blind SSRF with out-of-band detection

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/ssrf/blind/lab-out-of-band-detection
**Categoria:** SSRF

## Objetivo
Provar SSRF cego usando o header `Referer`, que o software de analytics do site processa fazendo requisições para validar ou registrar URLs de origem.

## Vulnerabilidade
O sistema de analytics da aplicação processa o header `Referer` das requisições — fazendo requisições HTTP para as URLs registradas. O atacante controla o `Referer` e pode apontar para um servidor externo (Burp Collaborator), confirmando que o servidor realiza requisições baseadas nesse header.

## Passos para resolver
1. Abrir o Burp Collaborator e copiar o subdomínio.
2. Navegar para qualquer página de produto.
3. Interceptar a requisição `GET /product?productId=1`.
4. Adicionar/substituir o header `Referer` pelo payload abaixo.
5. Enviar e verificar no Collaborator a chegada de interação DNS/HTTP.

## Payload
```http
GET /product?productId=1 HTTP/1.1
Host: TARGET.web-security-academy.net
Referer: http://SEU-SUBDOMINIO.oastify.com
```

## Por que funciona
Sistemas de analytics e logging frequentemente processam o header `Referer` para rastrear de onde os usuários chegaram ao site. Esse processamento pode incluir fazer requisições HTTP para validar a URL, fazer preview ou registrar o conteúdo da página de origem. O servidor faz a requisição de dentro da sua própria rede, sem o atacante precisar de acesso direto ao alvo. A interação DNS no Collaborator confirma a vulnerabilidade mesmo sem retorno visível na resposta HTTP.
