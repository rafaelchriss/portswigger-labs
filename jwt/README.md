# JWT Labs — PortSwigger Web Security Academy

Referência de labs de JSON Web Tokens cobrindo assinatura não verificada, `alg:none`, brute force de secret, JWK/JKU injection, KID path traversal e algorithm confusion.

| # | Arquivo | Nome do Lab | Nível | Técnica Principal |
|---|---------|-------------|-------|-------------------|
| 01 | [lab-01-unverified-signature.md](lab-01-unverified-signature.md) | JWT Authentication Bypass via Unverified Signature | Apprentice | `decode()` em vez de `verify()` — assinatura ignorada |
| 02 | [lab-02-alg-none-bypass.md](lab-02-alg-none-bypass.md) | JWT Authentication Bypass via Flawed Signature Verification | Apprentice | `alg:none` — token sem assinatura aceito |
| 03 | [lab-03-weak-signing-secret.md](lab-03-weak-signing-secret.md) | JWT Authentication Bypass via Weak Signing Secret | Practitioner | Brute force do secret HS256 com hashcat `-m 16500` |
| 04 | [lab-04-jwk-header-injection.md](lab-04-jwk-header-injection.md) | JWT Authentication Bypass via JWK Header Injection | Practitioner | Chave pública própria embedada no parâmetro `jwk` |
| 05 | [lab-05-jku-header-injection.md](lab-05-jku-header-injection.md) | JWT Authentication Bypass via JKU Header Injection | Practitioner | `jku` apontando para JWK Set malicioso no exploit server |
| 06 | [lab-06-kid-path-traversal.md](lab-06-kid-path-traversal.md) | JWT Authentication Bypass via KID Header Path Traversal | Practitioner | `kid` com path traversal para `/dev/null` + chave nula |
| 07 | [lab-07-algorithm-confusion.md](lab-07-algorithm-confusion.md) | JWT Authentication Bypass via Algorithm Confusion | Expert | Chave pública RS256 usada como secret HS256 |
| 08 | [lab-08-algorithm-confusion-no-exposed-key.md](lab-08-algorithm-confusion-no-exposed-key.md) | JWT Authentication Bypass via Algorithm Confusion Without Exposed Key | Expert | Recuperação matemática da chave pública via `sig2n` |

## Estrutura de um JWT
```
HEADER.PAYLOAD.SIGNATURE
eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJ3aWVuZXIifQ.ASSINATURA
```
Cada segmento é Base64URL — header e payload são apenas codificados, não criptografados.

## Fluxo de Teste Recomendado
1. Decodificar header e payload
2. Verificar algoritmo: `none`? HS256 com secret fraco? RS256?
3. Testar `alg:none` (variações: `None`, `NONE`, `nOnE`)
4. Brute force do secret: `hashcat -a 0 -m 16500 TOKEN wordlist.txt`
5. Verificar endpoints: `/jwks.json`, `/.well-known/openid-configuration`
6. Testar JWK injection (Embedded JWK attack)
7. Testar JKU injection (hospedar JWK Set externo)
8. Testar KID: path traversal (`../dev/null`), SQL injection
9. Algorithm confusion: chave pública como HMAC secret

## Ferramentas Usadas
- Burp Suite + JWT Editor Extension (BApp Store)
- hashcat (modo 16500 para JWT)
- jwt.io (debugger interativo)
- jwt_tool (`python3 jwt_tool.py`)
- Docker + `portswigger/sig2n` (Lab 08)
- Burp Decoder (codificação Base64)

## Credenciais Recorrentes
- Conta própria: `wiener:peter`
- Objetivo: alterar `sub` para `administrator`
- Ação final: `GET /admin/delete?username=carlos`
