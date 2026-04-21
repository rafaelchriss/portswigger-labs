# Lab 07 — Weak Isolation on Dual-Use Endpoint

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-weak-isolation-on-dual-use-endpoint  
**Categoria:** Business Logic

## Objetivo
Omitir o parâmetro `current-password` e alterar o parâmetro `username` para `administrator`, redefinindo a senha do administrador sem conhecê-la, para depois deletar `carlos`.

## Vulnerabilidade
O endpoint de mudança de senha (`/my-account/change-password`) serve tanto para usuários normais (que precisam da senha atual) quanto para admins (que podem mudar senha de outros usuários sem a senha atual). A lógica decide o comportamento com base nos parâmetros enviados — se o parâmetro `current-password` não estiver presente, assume que é uma operação admin. Qualquer usuário pode omitir esse parâmetro. Sempre verifique o papel do usuário no servidor, independentemente dos parâmetros enviados.

## Credenciais
- Usuário: `wiener:peter`

## Passos para resolver
1. Faça login como `wiener:peter`.
2. Acesse "My Account" e vá para a funcionalidade de mudança de senha.
3. Preencha os campos e clique em "Change password". Intercepte a requisição no Burp Suite.
4. Envie ao Burp Repeater.
5. Modifique a requisição:
   - Troque `username` de `wiener` para `administrator`
   - Remova completamente o parâmetro `current-password` (não deixe vazio, remova da requisição)
   - Defina uma nova senha que você escolher
6. Envie a requisição — o servidor processará como uma operação administrativa e alterará a senha do `administrator`.
7. Faça logout.
8. Faça login como `administrator` com a nova senha.
9. Acesse o painel admin e delete `carlos`.

## Requisições HTTP chave
Requisição original (legítima para wiener):
```http
POST /my-account/change-password HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
Content-Type: application/x-www-form-urlencoded

username=wiener&current-password=peter&new-password-1=novasenha&new-password-2=novasenha
```

Requisição modificada (ataque — sem current-password, username=administrator):
```http
POST /my-account/change-password HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
Content-Type: application/x-www-form-urlencoded

username=administrator&new-password-1=hacker123&new-password-2=hacker123
```

## Por que funciona
O endpoint usa a presença/ausência do parâmetro `current-password` como indicador do tipo de operação: com o parâmetro → operação de usuário comum (valida senha atual); sem o parâmetro → operação administrativa (não valida senha atual). Qualquer usuário pode controlar quais parâmetros envia. Ao omitir `current-password` e especificar `username=administrator`, a aplicação trata a requisição como uma redefinição administrativa de senha, sem verificar se o usuário da sessão tem realmente privilégios de administrador.
