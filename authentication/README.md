# Authentication Labs — PortSwigger Web Security Academy

Referência de labs de autenticação cobrindo força bruta, enumeração de usuários, bypass de MFA e falhas em mecanismos de reset/mudança de senha.

| # | Arquivo | Nome do Lab | Nível | Técnica Principal |
|---|---------|-------------|-------|-------------------|
| 01 | [lab-01-username-enum-different-responses.md](lab-01-username-enum-different-responses.md) | Username Enumeration via Different Responses | Apprentice | Mensagem de erro diferente para user válido vs inválido |
| 02 | [lab-02-2fa-simple-bypass.md](lab-02-2fa-simple-bypass.md) | 2FA Simple Bypass | Apprentice | Navegação direta para URL protegida após 1º fator |
| 03 | [lab-03-password-reset-broken-logic.md](lab-03-password-reset-broken-logic.md) | Password Reset Broken Logic | Apprentice | Token de reset não validado na submissão |
| 04 | [lab-04-username-enum-subtle-responses.md](lab-04-username-enum-subtle-responses.md) | Username Enumeration via Subtly Different Responses | Practitioner | Diferença sutil (ponto/espaço) + Grep-Extract |
| 05 | [lab-05-username-enum-response-timing.md](lab-05-username-enum-response-timing.md) | Username Enumeration via Response Timing | Practitioner | Canal lateral de timing + X-Forwarded-For bypass |
| 06 | [lab-06-broken-brute-force-ip-block.md](lab-06-broken-brute-force-ip-block.md) | Broken Brute-Force Protection, IP Block | Practitioner | Login intercalado para resetar contador |
| 07 | [lab-07-username-enum-account-lock.md](lab-07-username-enum-account-lock.md) | Username Enumeration via Account Lock | Practitioner | Bloqueio de conta como oráculo de username |
| 08 | [lab-08-2fa-broken-logic.md](lab-08-2fa-broken-logic.md) | 2FA Broken Logic | Practitioner | Parâmetro `verify` manipulável + brute force de código |
| 09 | [lab-09-brute-force-stay-logged-in-cookie.md](lab-09-brute-force-stay-logged-in-cookie.md) | Brute-Forcing a Stay-Logged-In Cookie | Practitioner | Cookie previsível `base64(user:md5(senha))` |
| 10 | [lab-10-offline-password-cracking.md](lab-10-offline-password-cracking.md) | Offline Password Cracking | Practitioner | XSS armazenado + cookie MD5 + hashcat |
| 11 | [lab-11-password-reset-poisoning-middleware.md](lab-11-password-reset-poisoning-middleware.md) | Password Reset Poisoning via Middleware | Practitioner | Header X-Forwarded-Host envenenando link de reset |
| 12 | [lab-12-brute-force-via-password-change.md](lab-12-brute-force-via-password-change.md) | Password Brute-Force via Password Change | Practitioner | Oráculo de mensagem de erro no formulário de troca |

## Ferramentas Usadas
- Burp Suite (Intruder: Sniper, Pitchfork, Cluster Bomb)
- Burp Repeater e Proxy
- hashcat (`-m 0` para MD5)
- Exploit Server (XSS + log de acesso)
- Navegador web

## Credenciais Recorrentes
- Conta própria: `wiener:peter`
- Vítima comum: `carlos:montoya`
- Wordlists: `auth-lab-usernames` e `auth-lab-passwords` (PortSwigger)
