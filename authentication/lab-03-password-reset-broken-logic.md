# Lab 03 — Password Reset Broken Logic

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic
**Categoria:** Authentication

## Objetivo
Explorar falha no reset de senha para acessar a conta de Carlos.

## Vulnerabilidade
O token de reset não é validado na submissão do formulário — pode ser deletado ou ignorado completamente. O servidor processa a mudança de senha com base apenas no campo `username`, sem verificar se o token temporário corresponde a um reset legítimo associado àquela conta.

## Credenciais
- Conta própria: `wiener:peter`
- Vítima: `carlos` (senha a ser sobrescrita)

## Passos para resolver
1. Acessar "Forgot your password?" e inserir próprio usuário (`wiener`)
2. Abrir o link de reset no email e capturar o `POST /forgot-password` no Burp
3. Enviar para Repeater e deletar o valor do token — confirmar que a requisição ainda funciona
4. Iniciar novo reset de senha
5. Capturar o `POST /forgot-password`, deletar o token (na URL e no corpo), alterar `username=carlos` e definir nova senha
6. Fazer login como carlos com a nova senha definida

## Payload / Exploit
```http
POST /forgot-password HTTP/1.1

temp-forgot-password-token=&username=carlos&new-password-1=hacked&new-password-2=hacked
```

## Por que funciona
O servidor aceita um token vazio no campo `temp-forgot-password-token` sem rejeitar a requisição. A lógica de negócio processa a mudança de senha apenas verificando se os dois campos de nova senha coincidem e alterando a conta identificada pelo `username` no corpo da requisição. Não há validação de posse do token — qualquer pessoa que saiba o username da vítima pode redefinir sua senha.
