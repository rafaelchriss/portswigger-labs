# Lab 08 — Referer-Based Access Control

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/access-control/lab-referer-based-access-control  
**Categoria:** Access Control

## Objetivo
Como `wiener`, adicionar um header `Referer` forjado para se elevar a administrador e deletar `carlos`.

## Vulnerabilidade
A aplicação controla o acesso ao endpoint `/admin-roles` verificando o header `Referer` da requisição. Se o `Referer` aponta para `/admin`, o acesso é permitido — sem verificar se o usuário é realmente administrador. O header `Referer` é controlado pelo cliente e pode ser forjado facilmente. Nunca use-o como mecanismo de controle de acesso.

## Credenciais
- Admin: `administrator:admin`
- Usuário: `wiener:peter`

## Passos para resolver
1. Faça login como `administrator:admin` e promova/rebaixe um usuário pelo painel admin.
2. Intercepte a requisição no Burp Suite. Observe que ela inclui o header `Referer: https://seu-lab.web-security-academy.net/admin` e que o método é GET com parâmetros na query string.
3. Note o formato exato da requisição.
4. Faça logout e entre como `wiener:peter`. Copie o cookie de sessão.
5. No Burp Repeater, monte a requisição com o cookie de `wiener`, parâmetro `username=wiener&action=upgrade` e o header `Referer` apontando para `/admin`.
6. Envie — o servidor verifica apenas o header `Referer` e aceita a requisição.
7. Acesse `/admin` para confirmar que `wiener` agora é administrador.
8. Delete `carlos`.

## Requisições HTTP chave
```http
GET /admin-roles?username=wiener&action=upgrade HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
Referer: https://seu-lab.web-security-academy.net/admin
```

## Por que funciona
O header HTTP `Referer` indica de qual página o usuário veio. A aplicação usa isso como "prova" de que o usuário estava no painel admin antes de fazer a requisição. Porém, o `Referer` é um header comum que qualquer cliente HTTP (incluindo o Burp Suite) pode definir com qualquer valor arbitrário. Não há verificação criptográfica ou de sessão — qualquer usuário pode forjar esse header.
