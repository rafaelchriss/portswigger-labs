# Lab 09 — User ID Controlled by Request Parameter

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter  
**Categoria:** Access Control

## Objetivo
Como `wiener`, acessar a conta de `carlos` e obter sua API key.

## Vulnerabilidade
O endpoint da conta do usuário usa o parâmetro `id` (com o nome do usuário) para determinar qual conta exibir. Não há verificação se o usuário logado corresponde ao `id` solicitado. Escalação horizontal clássica via IDOR — o servidor não verifica se o usuário da sessão tem permissão para acessar o recurso do `id` solicitado.

## Credenciais
- Usuário: `wiener:peter`

## Passos para resolver
1. Faça login como `wiener:peter`.
2. Observe que a URL da página "My Account" é: `GET /my-account?id=wiener`.
3. No Burp Suite (ou diretamente no navegador), modifique o parâmetro `id` para `carlos`.
4. A página exibirá a conta de `carlos`, incluindo sua API key.
5. Copie a API key e submeta como resposta do lab.

## Requisições HTTP chave
```http
GET /my-account?id=carlos HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
```

## Por que funciona
A aplicação usa o parâmetro `id` da query string para buscar o perfil do usuário no banco de dados, mas não cruza essa informação com a sessão ativa. O servidor deveria verificar se o `id` solicitado corresponde ao usuário da sessão atual. Como essa verificação não existe, qualquer usuário autenticado pode acessar o perfil de qualquer outro usuário simplesmente alterando o parâmetro `id` na URL.
