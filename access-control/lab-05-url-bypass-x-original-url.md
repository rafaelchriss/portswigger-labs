# Lab 05 — URL-Based Access Control Can Be Circumvented

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented  
**Categoria:** Access Control

## Objetivo
Contornar o bloqueio do front-end usando o header `X-Original-URL` e deletar `carlos`.

## Vulnerabilidade
A aplicação usa um firewall de front-end que bloqueia acesso externo a `/admin`, mas o framework back-end suporta o header `X-Original-URL` para reescrever a URL da requisição, contornando o bloqueio. Frameworks como Spring suportam headers não-padrão para reescrita de URL internamente. Se o front-end faz controle de acesso apenas pela URL visível, mas o back-end usa o header, o controle é completamente contornado.

## Credenciais
Nenhuma necessária.

## Passos para resolver
1. Tente acessar `/admin` diretamente — você receberá uma resposta `403 Forbidden`.
2. No Burp Suite, intercepte a requisição e envie ao Repeater.
3. Modifique a requisição para usar o header `X-Original-URL: /admin` com a URL principal como `/`.
4. Envie a requisição — o painel admin será exibido.
5. Para deletar `carlos`, passe os parâmetros na query string da URL principal e o caminho real no header.
6. Envie a requisição — `carlos` será deletado e o lab será resolvido.

## Requisições HTTP chave
```http
GET / HTTP/1.1
Host: seu-lab.web-security-academy.net
X-Original-URL: /admin
```

Para deletar carlos:
```http
GET /?username=carlos HTTP/1.1
Host: seu-lab.web-security-academy.net
X-Original-URL: /admin/delete
```

## Por que funciona
O front-end (proxy/WAF) verifica apenas a URL da linha da requisição (`GET /`) e libera por ser um caminho público. O back-end, porém, respeita o header `X-Original-URL` e roteia a requisição para `/admin`. O controle de acesso é aplicado em uma camada que não vê o header, enquanto a camada que vê o header não aplica controle de acesso. Os parâmetros ficam na query string da URL visível porque o back-end os captura de lá ao processar o `X-Original-URL`.
