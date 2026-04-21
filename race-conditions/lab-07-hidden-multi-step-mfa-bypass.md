# Lab 07 — Hidden Multi-Step Sequences (MFA Bypass)

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/race-conditions  
**Categoria:** Race Conditions

## Objetivo
Explorar estados intermediários em um fluxo de autenticação multi-fator (MFA), acessando o dashboard durante a janela após a autenticação inicial mas antes da MFA ser enforçada.

## Vulnerabilidade
O fluxo de login com MFA é implementado em duas etapas sequenciais:
1. `POST /login` → autentica credenciais, seta `session['userid']`
2. Redireciona para MFA → seta `session['enforce_mfa'] = true`

Durante a race window entre as etapas 1 e 2, o usuário está autenticado (`userid` está definido) mas a MFA ainda não foi enforçada (`enforce_mfa` não está setado). Acessar o dashboard nessa janela bypassa a verificação de MFA.

## Passos para resolver
1. Faça login com as credenciais alvo — observe o fluxo de redirect para MFA.
2. Capture a requisição `POST /login` no Burp Proxy.
3. No Repeater, crie um grupo com:
   - Aba 1: `POST /login` com credenciais corretas
   - Aba 2: `GET /dashboard` (ou endpoint protegido)
4. Envie o grupo em paralelo.
5. A requisição ao dashboard chega durante a janela após autenticação mas antes da MFA ser enforçada.
6. Se o dashboard retornar 200 OK (em vez de redirect para MFA), o bypass foi bem-sucedido.

## Payload / Script

**Aba 1 — login:**
```
POST /login HTTP/2
Host: SEU-LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=carlos&password=SENHA&csrf=CSRF-TOKEN
```

**Aba 2 — acesso ao dashboard durante a janela:**
```
GET /dashboard HTTP/2
Host: SEU-LAB-ID.web-security-academy.net
Cookie: session=MESMA-SESSION-COOKIE-DO-LOGIN
```

**Diagrama da race window:**
```
POST /login → session['userid'] definido
GET /dashboard → antes de session['enforce_mfa'] ser setado
```

**Enviar em paralelo:** `Send group (parallel)` no Repeater

## Por que funciona
A implementação de MFA não é atômica — o estado de autenticação (`userid`) é setado em uma operação de banco de dados, e o estado de enforçamento de MFA (`enforce_mfa`) é setado em outra. Entre essas duas escritas existe uma race window. Se uma requisição ao dashboard chega após o `userid` ser setado mas antes do `enforce_mfa` ser setado, a verificação de MFA encontra `enforce_mfa` como `None/null/false` e permite o acesso, pois o `userid` já está presente indicando autenticação bem-sucedida. O single-packet attack maximiza a chance de a segunda requisição ser processada exatamente nessa janela.
