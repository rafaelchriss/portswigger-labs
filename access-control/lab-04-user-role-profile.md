# Lab 04 — User Role Can Be Modified in User Profile

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile  
**Categoria:** Access Control

## Objetivo
Modificar o `roleid` na requisição de atualização de perfil para obter acesso de administrador e deletar `carlos`.

## Vulnerabilidade
A API de atualização de perfil retorna um objeto JSON com o papel do usuário, e aceita parâmetros extras na requisição, permitindo que o usuário injete um `roleid` arbitrário. Isso é chamado de "mass assignment" ou "auto-binding" — o servidor não deveria aceitar `roleid` como campo editável pelo usuário.

## Credenciais
- Usuário: `wiener`
- Senha: `peter`

## Passos para resolver
1. Faça login com `wiener:peter`.
2. Navegue para a página "My Account" e observe o formulário de atualização de email.
3. Insira um email válido qualquer e clique em "Update email".
4. Intercepte essa requisição POST no Burp Suite.
5. Observe a resposta do servidor — ela retorna um JSON com informações do usuário, incluindo o `roleid`.
6. Envie a requisição ao Burp Repeater.
7. Modifique o corpo da requisição para incluir o parâmetro `roleid` com valor `2` (admin).
8. Envie a requisição modificada. A resposta confirmará que o `roleid` agora é `2`.
9. Navegue para `/admin` — o acesso será concedido.
10. Delete o usuário `carlos`.

## Requisições HTTP chave
```http
POST /my-account/change-email HTTP/1.1
Host: seu-lab.web-security-academy.net
Content-Type: application/json

{"email":"test@test.com","roleid":2}
```

Resposta do servidor:
```json
{"username":"wiener","email":"test@test.com","roleid":2}
```

## Por que funciona
A API aceita parâmetros adicionais sem validação (mass assignment). O servidor processa todos os campos enviados no corpo JSON e os aplica ao objeto do usuário, incluindo campos que não deveriam ser modificáveis pelo próprio usuário, como `roleid`. A API deveria ter uma lista branca (allowlist) de campos permitidos para atualização pelo usuário.
