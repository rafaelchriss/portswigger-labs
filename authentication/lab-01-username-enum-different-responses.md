# Lab 01 — Username Enumeration via Different Responses

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses
**Categoria:** Authentication

## Objetivo
Enumerar um username válido, fazer brute force da senha e acessar a conta.

## Vulnerabilidade
Mensagem de erro diferente para usuário válido ("Incorrect password") vs inválido ("Invalid username"). Essa discrepância permite identificar quais usernames existem no sistema antes de atacar a senha.

## Credenciais
- Conta de teste: `wiener:peter`
- Vítima: username e senha descobertos via brute force
- Wordlists: `/web-security/authentication/auth-lab-usernames` e `auth-lab-passwords`

## Passos para resolver
1. Submeter credenciais inválidas no formulário de login
2. Capturar requisição `POST /login` no Burp Proxy > HTTP history
3. Enviar para Burp Intruder — marcar parâmetro `username` como posição `§§`
4. Ataque Sniper com lista de usernames candidatos
5. Identificar resposta com mensagem diferente ("Incorrect password" em vez de "Invalid username")
6. Limpar posições e marcar parâmetro `password`
7. Novo ataque Sniper com lista de senhas
8. Localizar resposta com status `302`
9. Fazer login com credenciais descobertas

## Payload / Exploit
```http
POST /login HTTP/1.1

username=§candidate§&password=invalid

# Fase 2 — depois de descobrir o username
username=USUARIO_VALIDO&password=§candidate§
```

## Por que funciona
O servidor retorna mensagens de erro distintas dependendo se o username existe ou não. "Invalid username" indica que o usuário não foi encontrado; "Incorrect password" confirma que o username é válido e a verificação chegou até a etapa da senha. Essa diferença semântica permite enumerar usuários válidos antes de exaurir senhas apenas contra o alvo confirmado.
