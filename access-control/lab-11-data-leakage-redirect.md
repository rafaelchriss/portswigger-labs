# Lab 11 — User ID Controlled by Request Parameter with Data Leakage in Redirect

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect  
**Categoria:** Access Control

## Objetivo
Interceptar a resposta de redirecionamento antes que o navegador siga o redirect e extrair a API key de `carlos`.

## Vulnerabilidade
Quando um usuário não autorizado tenta acessar a página de outro usuário, a aplicação redireciona para outra página. Porém, o corpo da resposta de redirecionamento (302) ainda contém os dados sensíveis do usuário alvo antes de redirecionar. Mesmo que a aplicação redirecione usuários não autorizados, se o conteúdo sensível é renderizado antes do redirect no corpo da resposta HTTP, ele pode ser lido por qualquer ferramenta que intercepte o tráfego antes do navegador seguir o redirecionamento.

## Credenciais
- Usuário: `wiener:peter`

## Passos para resolver
1. Faça login como `wiener:peter`.
2. Tente acessar a conta de `carlos`: `GET /my-account?id=carlos`.
3. O servidor responde com `302 Found`, redirecionando para a página de login ou inicial.
4. Para ver a resposta antes do redirect, use o Burp Suite:
   - Abra Proxy > Intercept > "Intercept server responses"
   - Ou no Burp Repeater, envie a requisição e observe a resposta completa.
5. Na resposta `302`, examine o corpo da resposta HTTP — ele contém o HTML da página da conta de `carlos`, incluindo a API key.
6. Copie a API key e submeta.

## Requisições HTTP chave
```http
GET /my-account?id=carlos HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
```

Resposta do servidor (302 com corpo):
```http
HTTP/1.1 302 Found
Location: /login

<html>
...
Your API Key is: AbCdEf123456XyZ...
...
</html>
```

## Por que funciona
A aplicação gera o HTML completo da página (incluindo dados sensíveis) e depois adiciona o header de redirecionamento `Location`. O navegador normalmente segue o redirect automaticamente e descarta o corpo da resposta 302. Porém, o corpo da resposta é transmitido na mesma resposta HTTP e pode ser lido por ferramentas como o Burp Suite antes do redirect ser seguido. A aplicação deveria não renderizar dados sensíveis antes de verificar a autorização.
