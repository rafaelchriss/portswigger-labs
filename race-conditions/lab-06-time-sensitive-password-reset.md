# Lab 06 — Exploiting Time-Sensitive Vulnerabilities

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/race-conditions/lab-race-conditions-exploiting-time-sensitive-vulnerabilities  
**Categoria:** Race Conditions

## Objetivo
Resetar a senha de `carlos` explorando tokens de reset gerados apenas com timestamp (sem salt por usuário), fazendo com que dois resets disparados no mesmo milissegundo produzam tokens idênticos.

## Vulnerabilidade
O token de reset de senha é gerado via hash (ex: SHA-1) de apenas o timestamp atual, sem incluir o username ou salt aleatório. Dois usuários que disparam o reset no exato mesmo milissegundo recebem tokens idênticos. Usando single-packet attack para sincronizar dois resets simultâneos (um para wiener, um para carlos), o atacante recebe o token por email e usa-o para resetar a senha de carlos.

## Passos para resolver
1. Dispare um reset de senha para sua conta (`wiener`). Observe o token — comprimento fixo, muda a cada reset, sem indicação do usuário.
2. Para sincronizar requisições de sessões diferentes, você precisa de 2 cookies CSRF distintos.
3. No Repeater, crie 2 abas com `POST /forgot-password`:
   - Aba 1: sessão e CSRF token para `wiener`
   - Aba 2: sessão e CSRF token para `carlos` (use segunda aba do navegador)
4. **Remova o cookie de sessão** das requisições de reset (o endpoint aceita sem autenticação).
5. Agrupe as 2 abas e envie em paralelo (single-packet attack).
6. Verifique seu email client — você recebeu um link de reset.
7. O token no link é idêntico ao gerado para carlos (mesmo timestamp).
8. Acesse o link de reset de carlos com o token obtido.
9. Defina nova senha para carlos, faça login e acesse o painel admin para deletar o usuário alvo.

## Payload / Script

**Aba 1 — reset para wiener:**
```
POST /forgot-password HTTP/2
Host: SEU-LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

csrf=CSRF-TOKEN-WIENER&username=wiener
```

**Aba 2 — reset para carlos:**
```
POST /forgot-password HTTP/2
Host: SEU-LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

csrf=CSRF-TOKEN-CARLOS&username=carlos
```

**Usar token obtido para reset de carlos:**
```
GET /forgot-password?temp-forgot-password-token=TOKEN-OBTIDO-NO-EMAIL HTTP/2
```

**Configuração no Repeater:**
- Agrupar as 2 abas no mesmo grupo
- `Send group (parallel)` — single-packet attack

## Por que funciona
O gerador de tokens usa `SHA1(timestamp_atual)` sem incluir o username ou qualquer valor aleatório. Dois tokens gerados no mesmo milissegundo são matematicamente idênticos. O single-packet attack via HTTP/2 faz com que ambas as requisições de reset cheguem ao servidor no mesmo instante, sendo processadas quase simultaneamente pela mesma CPU thread — aumentando drasticamente a probabilidade de ambas executarem `timestamp_atual` no mesmo milissegundo. O atacante recebe o token para `wiener` por email mas, como é idêntico ao de `carlos`, pode usá-lo para acessar o formulário de reset de senha de carlos.
