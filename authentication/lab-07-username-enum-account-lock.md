# Lab 07 — Username Enumeration via Account Lock

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock
**Categoria:** Authentication

## Objetivo
Usar o mecanismo de bloqueio de conta para confirmar um username válido e depois crackear a senha da conta identificada.

## Vulnerabilidade
Apenas contas existentes no sistema ativam a mensagem de bloqueio por excesso de tentativas. Contas inexistentes retornam sempre a mesma mensagem genérica, independente do número de tentativas. Essa diferença de comportamento permite confirmar a existência de um username.

## Credenciais
- Wordlists: `/web-security/authentication/auth-lab-usernames` e `auth-lab-passwords`

## Passos para resolver
1. Capturar `POST /login` e enviar para Intruder com ataque **Cluster Bomb**
2. Configurar duas posições:
   - Posição 1: `username=§candidate§` (lista de usernames)
   - Posição 2: `§§` vazio no final do body (5 payloads nulos — para repetir 5 vezes cada username)
3. Executar — procurar resposta com "You have made too many incorrect login attempts"
4. Com username confirmado, novo ataque Sniper na `password`
5. Usar Grep-Match para detectar ausência da mensagem de erro (resposta sem erro = sucesso)
6. Aguardar ~1 minuto antes do login final para que o bloqueio expire automaticamente

## Payload / Exploit
```http
POST /login HTTP/1.1

username=§candidate§&password=invalid§§

# Posição 2: lista de 5 payloads nulos (string vazia repetida 5x)
# Isso força 5 tentativas por username, suficiente para acionar o bloqueio
```

## Por que funciona
O Cluster Bomb combina cada username com cada payload da segunda posição, resultando em múltiplas tentativas consecutivas para cada username. Quando um username existe, após N tentativas o servidor retorna "You have made too many incorrect login attempts" — mensagem que nunca aparece para usernames inexistentes. Na fase 2, o brute force da senha funciona porque a mensagem de bloqueio desaparece quando a senha correta é submetida (o servidor autentica antes de checar o contador), ou porque o bloqueio expira após ~1 minuto.
