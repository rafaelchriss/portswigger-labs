# Lab 02 — 2FA Simple Bypass

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass
**Categoria:** Authentication

## Objetivo
Acessar a conta de Carlos sem possuir o código 2FA dele.

## Vulnerabilidade
O sistema não valida se o segundo fator foi completado antes de conceder acesso a páginas protegidas. Após o primeiro fator (senha), o servidor marca o usuário como "parcialmente autenticado" mas não impede a navegação direta para áreas protegidas, concedendo acesso completo sem o código 2FA.

## Credenciais
- Conta própria: `wiener:peter`
- Vítima: `carlos:montoya`

## Passos para resolver
1. Fazer login com conta própria (`wiener:peter`) e verificar o email para entender o fluxo 2FA
2. Anotar a URL da página de conta (`/my-account`)
3. Logout e fazer login com credenciais da vítima (`carlos:montoya`)
4. Quando solicitado o código 2FA, modificar manualmente a URL para `/my-account`
5. O sistema concede acesso sem validar o segundo fator

## Payload / Exploit
```
# Nenhum payload especial necessário
# Após inserir carlos:montoya e ser redirecionado para /login2,
# navegar diretamente para:
https://LAB-ID.web-security-academy.net/my-account
```

## Por que funciona
A aplicação verifica a senha corretamente no primeiro passo, mas assume que qualquer usuário que chegou à tela de 2FA já pode ser tratado como autenticado nas rotas protegidas. O servidor não mantém um estado de "autenticação pendente" que bloqueie o acesso às páginas internas — a simples existência de uma sessão parcial é suficiente para que as páginas protegidas sejam servidas.
