# Lab 06 — Method-Based Access Control Can Be Circumvented

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-method-based-access-control-can-be-circumvented  
**Categoria:** Access Control

## Objetivo
Como usuário `wiener`, contornar o controle de acesso baseado em método HTTP para escalar privilégios e deletar `carlos`.

## Vulnerabilidade
A aplicação implementa controles de acesso baseados no método HTTP, bloqueando POST mas não verificando adequadamente outros métodos como GET ou POSTX para a mesma ação administrativa. Controles de acesso que verificam apenas o método HTTP são insuficientes — a mesma ação deve ser protegida independentemente do método HTTP utilizado.

## Credenciais
- Admin: `administrator:admin`
- Usuário: `wiener:peter`

## Passos para resolver
1. Faça login como `administrator:admin` e acesse o painel admin.
2. Promova ou rebaixe um usuário qualquer e intercepte a requisição no Burp Suite. Anote o formato: `POST /admin-roles` com body `username=carlos&action=upgrade`.
3. Faça logout e entre como `wiener:peter`. Copie o cookie de sessão de `wiener`.
4. No Burp Repeater, use a requisição de admin capturada anteriormente, mas troque o cookie pelo de `wiener`.
5. Envie a requisição POST — você receberá `401 Unauthorized`.
6. Troque o método de `POST` para `GET` e mova os parâmetros para a query string.
7. Envie — o servidor pode processar a requisição sem verificar o método.
8. Se ainda bloqueado, tente converter para `POSTX` (método não-padrão) via "Change request method" no Burp Repeater.
9. Verifique que `wiener` agora tem status de administrador.

## Requisições HTTP chave
Requisição original (bloqueada):
```http
POST /admin-roles HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
Content-Type: application/x-www-form-urlencoded

username=carlos&action=upgrade
```

Requisição modificada (contorna o bloqueio):
```http
GET /admin-roles?username=wiener&action=upgrade HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
```

## Por que funciona
A aplicação verifica o controle de acesso apenas para o método POST em `/admin-roles`. Quando a mesma ação é executada via GET (ou método não-padrão como POSTX), a verificação de autorização não é acionada. O back-end processa a lógica de negócio (upgrade de role) independentemente do método HTTP, mas a camada de autorização só verifica POST.
