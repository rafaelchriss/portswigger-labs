# Lab 05 — Username Enumeration via Response Timing

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing
**Categoria:** Authentication

## Objetivo
Usar o timing de resposta para identificar usernames válidos, bypassando o rate limiting via header `X-Forwarded-For`.

## Vulnerabilidade
O servidor processa a verificação de senha apenas para usuários que existem no banco de dados. Para usuários inexistentes, retorna imediatamente. Para usuários existentes, executa o algoritmo de hash da senha submetida e compara — operação que consome tempo proporcional ao tamanho da senha. Isso cria um canal lateral de timing.

## Credenciais
- Wordlists: `/web-security/authentication/auth-lab-usernames` e `auth-lab-passwords`

## Passos para resolver
1. Adicionar header `X-Forwarded-For` com valor numérico para bypassar rate limiting por IP
2. Enviar para Intruder com ataque **Pitchfork** (duas posições simultâneas):
   - Posição 1: `X-Forwarded-For: §1§` (lista de números 1-100 para variar o IP aparente)
   - Posição 2: `username=§candidate§` (lista de usernames)
3. Usar senha muito longa (~100 chars) para ampliar a diferença de tempo no hashing
4. Analisar coluna "Response received" — tempo significativamente maior = username válido
5. Novo ataque Pitchfork com o username identificado e lista de senhas
6. Localizar resposta `302`

## Payload / Exploit
```http
POST /login HTTP/1.1
X-Forwarded-For: §1§

username=§candidate§&password=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
```

## Por que funciona
Algoritmos de hash seguros (bcrypt, Argon2, PBKDF2) são intencionalmente lentos. Quando o username existe, o servidor executa o hash da senha submetida para comparar — quanto maior a senha, mais tempo o hashing consome. Para usernames inexistentes, o servidor retorna imediatamente sem calcular nenhum hash. A senha de 100 caracteres amplifica essa diferença para ~500ms, tornando-a mensurável. O `X-Forwarded-For` variado engana o rate limiter que rastreia IPs.
