# Lab 08 — 2FA Broken Logic

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic
**Categoria:** Authentication

## Objetivo
Explorar lógica falha do 2FA para acessar a conta de Carlos sem possuir o código 2FA dele.

## Vulnerabilidade
O parâmetro `verify` no cookie controla para qual conta o código 2FA é gerado e validado. O servidor não verifica se o usuário que faz a requisição ao `GET /login2` é o mesmo que completou o primeiro fator de autenticação — qualquer valor pode ser inserido no cookie `verify`, e o servidor gerará um código 2FA para aquela conta.

## Credenciais
- Conta própria: `wiener:peter`
- Vítima: `carlos`

## Passos para resolver
1. Fazer login com `wiener:peter` e estudar o fluxo completo do `POST /login2`
2. Interceptar `GET /login2` e enviar ao Repeater
3. Alterar cookie `verify=carlos` e enviar — isso força o servidor a gerar um código 2FA para Carlos
4. Fazer login novamente com wiener, submeter código inválido, capturar `POST /login2`
5. Enviar para Intruder:
   - Alterar `verify=carlos` no cookie
   - Marcar `mfa-code=§0000§` como posição
6. Configurar payload numérico de 0000 a 9999 (4 dígitos, com padding de zeros)
7. Executar brute force e identificar resposta `302`
8. Carregar a resposta `302` no navegador para completar o login como Carlos

## Payload / Exploit
```http
POST /login2 HTTP/1.1
Cookie: verify=carlos; session=...

mfa-code=§0000§
```

## Por que funciona
O servidor usa o parâmetro `verify` do cookie para determinar para qual conta validar o código 2FA, sem verificar se houve um primeiro fator de autenticação para essa conta na sessão atual. Ao manipular o `verify` para `carlos` no `GET /login2`, forçamos o servidor a gerar um código válido para Carlos. Com apenas 10.000 combinações possíveis (0000-9999), o brute force é trivial — especialmente se o servidor não tiver proteção contra múltiplas tentativas no endpoint `/login2`.
