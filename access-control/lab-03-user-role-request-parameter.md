# Lab 03 — User Role Controlled by Request Parameter

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter  
**Categoria:** Access Control

## Objetivo
Fazer login como `wiener` e manipular o cookie para obter acesso de administrador e deletar `carlos`.

## Vulnerabilidade
A aplicação determina o papel (role) do usuário com base em um cookie que pode ser manipulado pelo próprio usuário. Nunca armazene informações de privilégio em cookies ou parâmetros controlados pelo usuário sem assinatura criptográfica. Um cookie `Admin=true` pode ser trivialmente falsificado.

## Credenciais
- Usuário: `wiener`
- Senha: `peter`

## Passos para resolver
1. Abra o Burp Suite e configure o navegador para usar o proxy.
2. Faça login com as credenciais `wiener:peter`.
3. Observe os cookies definidos após o login: `Cookie: session=abc123; Admin=false`.
4. Tente acessar `/admin` — você receberá uma resposta de acesso negado.
5. Intercepte qualquer requisição com o Burp Suite (Proxy > Intercept).
6. Modifique o cookie `Admin` de `false` para `true`.
7. Envie a requisição modificada.
8. Agora acesse `/admin` com o cookie alterado — o acesso será concedido.
9. Delete o usuário `carlos` pelo painel administrativo.

## Requisições HTTP chave
```http
GET /admin HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=abc123; Admin=true
```

## Por que funciona
A aplicação não usa assinatura criptográfica (como JWT ou HMAC) para proteger o valor do cookie. O servidor confia cegamente no valor `Admin=true` enviado pelo cliente sem verificar sua autenticidade. Qualquer usuário com acesso ao Burp Suite ou às ferramentas de desenvolvedor do navegador pode modificar o valor do cookie antes de enviá-lo ao servidor.
