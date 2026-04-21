# Lab 11 — Authentication Bypass via Encryption Oracle

**Nível:** Expert  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-encryption-oracle  
**Categoria:** Business Logic

## Objetivo
Usar os oráculos de criptografia e descriptografia para criar um cookie `stay-logged-in` forjado para `administrator` e acessar o painel admin para deletar `carlos`.

## Vulnerabilidade
A aplicação usa um cookie `stay-logged-in` com formato `username:timestamp` criptografado com AES-128-CBC. A aplicação expõe dois "oráculos":
1. **Oracle de criptografia**: o campo de email em notificações criptografa texto arbitrário e reflete o ciphertext no cookie.
2. **Oracle de descriptografia**: o cookie `notification` descriptografa texto arbitrário e exibe o resultado na resposta.

Combinando os dois oráculos com manipulação de blocos CBC, é possível forjar um cookie `stay-logged-in` válido para o `administrator`. Nunca exponha oráculos de criptografia em funcionalidades acessíveis ao usuário.

## Credenciais
- Usuário: `wiener:peter`

## Passos para resolver

### Fase 1: Entender os oráculos
1. Faça login como `wiener:peter` com "Stay logged in" marcado. Observe os cookies: `session=...` e `stay-logged-in=...`.
2. Use o Burp Repeater para entender os dois oráculos:
   - **Oracle de criptografia**: requisição que aceita um email e retorna um ciphertext no header `Set-Cookie: notification=...`
   - **Oracle de descriptografia**: envie um ciphertext no cookie `notification=...` e observe o texto descriptografado na resposta

### Fase 2: Descriptografar o cookie atual
3. Copie o valor do cookie `stay-logged-in` atual.
4. Na requisição de descriptografia, cole o valor no cookie `notification`.
5. A resposta revelará o conteúdo descriptografado, ex: `wiener:1703001234567`.
6. Anote o timestamp.

### Fase 3: Criptografar o valor alvo
7. O objetivo é criptografar `administrator:timestamp` usando o oracle de criptografia.
8. Envie uma requisição ao oracle de criptografia com o email: `email=administrator:1703001234567`.
9. Observe o ciphertext retornado no cookie `notification`.
10. Problema: o oracle criptografa `Invalid email address: administrator:timestamp` — o prefixo `Invalid email address: ` é adicionado automaticamente (23 bytes).

### Fase 4: Eliminar o prefixo usando manipulação de blocos CBC
AES-CBC criptografa em blocos de 16 bytes. O prefixo `Invalid email address: ` tem 23 bytes:
- Bloco 1 (bytes 0-15): `Invalid email ad`
- Bloco 2 (bytes 16-31): `dress: ` + primeiros 9 bytes dos dados

Para que `administrator` comece exatamente no início do bloco 3, adicione **9 bytes de padding** antes:
```
email=xxxxxxxxxadministrator:1703001234567
```
Agora `Invalid email address: xxxxxxxxx` ocupa exatamente 32 bytes (2 blocos completos), e `administrator:...` começa no bloco 3.

11. Envie o email com 9 bytes de padding e obtenha o ciphertext.

### Fase 5: Remover os blocos do prefixo
12. Copie o ciphertext do cookie `notification`.
13. No Burp Decoder:
    - URL decode → Base64 decode → resultado em bytes brutos
14. Delete os primeiros 32 bytes (2 blocos × 16 bytes = prefixo completo).
15. Recodifique: Base64 encode → URL encode.
16. Verifique usando o oracle de descriptografia: envie o ciphertext manipulado no cookie `notification` e confirme que o resultado é `administrator:1703001234567`.

### Fase 6: Usar o cookie forjado
17. Substitua o valor do cookie `stay-logged-in` pelo ciphertext forjado e recodificado.
18. Navegue para `/admin` com esse cookie.
19. A aplicação descriptografará o cookie, verá `administrator:timestamp` e concederá acesso de administrador.
20. Delete o usuário `carlos`.

## Requisições HTTP chave
Oracle de criptografia (com padding de 9 bytes):
```http
POST /email-notification HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
Content-Type: application/x-www-form-urlencoded

email=xxxxxxxxxadministrator:1703001234567
```

Oracle de descriptografia (verificar resultado):
```http
GET / HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: notification=[ciphertext-manipulado-url-encoded]
```

Requisição final com cookie forjado:
```http
GET /admin HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: stay-logged-in=[ciphertext-forjado-url-encoded]
```

## Por que funciona
### Resumo da manipulação de blocos CBC

| Etapa | Ação |
|-------|------|
| 1 | Descriptografar `stay-logged-in` atual → `wiener:timestamp` |
| 2 | Criptografar `xxxxxxxxxadministrator:timestamp` → ciphertext longo |
| 3 | Remover primeiros 32 bytes do ciphertext (prefixo de 2 blocos) |
| 4 | Usar ciphertext resultante como `stay-logged-in` |

Em AES-CBC, cada bloco de ciphertext descriptografa independentemente. Os primeiros 32 bytes do ciphertext correspondem ao plaintext dos dois primeiros blocos (`Invalid email address: xxxxxxxxx`). Ao remover esses 32 bytes, os blocos restantes descriptografam para `administrator:timestamp...` — exatamente o valor que precisamos no cookie. O IV do primeiro bloco remanescente ficará corrompido, causando lixo nos primeiros 16 bytes descriptografados, mas isso não importa porque o timestamp pode ter alguns bytes corrompidos e ainda assim o `username:` ser reconhecido corretamente antes da posição corrompida (dependendo da implementação).
