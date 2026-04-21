# Lab 09 — Authentication Bypass via Flawed State Machine

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine  
**Categoria:** Business Logic

## Objetivo
Fazer login e descartar a requisição de seleção de role para que a aplicação atribua automaticamente o papel de administrador, e então deletar `carlos`.

## Vulnerabilidade
O processo de login tem duas etapas: autenticação (usuário/senha) e seleção de papel/role. Se a segunda etapa for interceptada e descartada (nunca enviada), a aplicação assume um papel padrão que resulta em privilégios elevados em vez de negar o acesso. A máquina de estado do login assume que o usuário sempre completará todas as etapas. Sempre defina um estado padrão seguro (menor privilégio).

## Credenciais
- Usuário: `wiener:peter`

## Passos para resolver
1. Configure o Burp Suite para interceptar requisições (Proxy > Intercept ON).
2. Inicie o login com `wiener:peter`.
3. A primeira requisição `POST /login` com credenciais é enviada e você é redirecionado para a seleção de papel (role selector page).
4. A próxima requisição será algo como `POST /role-selector` com `role=user`.
5. Não envie essa requisição. No Burp, clique em "Drop" (descartar) a requisição para a página/ação de seleção de role.
6. Desligue o Intercept (Intercept OFF).
7. No navegador, navegue diretamente para `/`.
8. A aplicação, não sabendo que a seleção de role foi pulada, atribui um role padrão — que resulta em acesso de administrador.
9. Acesse `/admin` — você terá acesso completo.
10. Delete `carlos`.

## Requisições HTTP chave
Etapa 1 — Login (enviada normalmente):
```http
POST /login HTTP/1.1
Host: seu-lab.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=wiener&password=peter
```

Etapa 2 — Seleção de role (DESCARTAR no Burp — não enviar):
```http
POST /role-selector HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[novo-cookie-pós-login]
Content-Type: application/x-www-form-urlencoded

role=user
```

Após descartar, navegar diretamente para:
```http
GET / HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-pós-login]
```

## Por que funciona
A máquina de estado do login tem um bug de design: quando a sessão fica em estado "autenticado mas sem role definida" (porque a etapa de seleção foi pulada), a aplicação atribui um role padrão que é administrador em vez de negar o acesso ou atribuir o role de menor privilégio. O design correto seria: (1) atribuir o menor privilégio como padrão e (2) exigir que a seleção de role seja completada antes de conceder qualquer acesso.
