# Lab 04 — Username Enumeration via Subtly Different Responses

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses
**Categoria:** Authentication

## Objetivo
Detectar diferença sutil nas mensagens de erro (ex.: ausência de ponto final) para enumerar um username válido e depois crackear a senha.

## Vulnerabilidade
Uma mensagem de erro tem um espaço ou caractere extra (ponto final, espaço) para usuários válidos. Diferente do Lab 01 onde a mensagem é completamente diferente, aqui a diferença é quase imperceptível — por exemplo, "Invalid username or password." vs "Invalid username or password" (com ou sem ponto).

## Credenciais
- Wordlists: `/web-security/authentication/auth-lab-usernames` e `auth-lab-passwords`

## Passos para resolver
1. Submeter credenciais inválidas e capturar o `POST /login`
2. Enviar para Intruder, marcar `username` como posição
3. Aba Settings > Grep - Extract: adicionar extração do texto da mensagem de erro (selecionar a mensagem completa na resposta)
4. Executar ataque Sniper com lista de usernames
5. Ordenar pela coluna de mensagem extraída — identificar anomalia (espaço ou ponto a mais/menos)
6. Confirmar o username e repetir Sniper com lista de senhas marcando `password`
7. Localizar resposta `302`

## Payload / Exploit
```http
POST /login HTTP/1.1

username=§candidate§&password=randompassword
```

## Por que funciona
O Grep-Extract captura o texto exato da mensagem de erro de cada resposta e o exibe em uma coluna separada na tabela do Intruder. Ao ordenar pela coluna extraída, a anomalia de um único caractere fica visível — o username válido gera uma mensagem ligeiramente diferente, provavelmente porque o código do servidor segue um caminho de execução diferente ao encontrar o usuário e formatar a resposta.
