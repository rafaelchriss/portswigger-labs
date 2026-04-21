# Lab 07 — JWT Authentication Bypass via Algorithm Confusion

**Nível:** Expert
**URL:** https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion
**Categoria:** JWT

## Objetivo
Explorar algorithm confusion para forjar um JWT assinado com HS256 usando a chave pública RS256 do servidor como secret HMAC, e acessar o painel admin para deletar Carlos.

## Vulnerabilidade
A implementação de verificação JWT não restringe o algoritmo aceito. Quando o servidor usa código similar a `jwt.verify(token, publicKey)` sem especificar o algoritmo esperado, a biblioteca aceita tanto RS256 quanto HS256. Com HS256, a `publicKey` (normalmente usada para verificação assimétrica) é tratada como o secret HMAC — e como a chave pública é conhecida, o atacante pode assinar tokens válidos.

## Credenciais
- Conta própria: `wiener:peter`

## Passos para resolver

**Parte 1 — Obter a chave pública do servidor**:
1. Acessar `/jwks.json` no navegador e copiar o objeto JWK completo

**Parte 2 — Gerar chave de assinatura maliciosa**:
2. No JWT Editor Keys, criar nova chave RSA e colar o JWK copiado (para ter o objeto da chave do servidor no editor)
3. Clicar em "Copy Public Key as PEM"
4. Codificar o PEM em Base64 usando o Decoder do Burp
5. Criar nova chave simétrica no JWT Editor e substituir o valor `k` pelo PEM em Base64

**Parte 3 — Forjar e assinar o JWT**:
6. Capturar JWT de `GET /my-account` e enviar ao Repeater
7. Alterar o path para `/admin`
8. Na aba JSON Web Token, modificar:
   ```json
   // Header
   {"alg": "HS256"}
   // Payload
   {"sub": "administrator"}
   ```
9. Assinar com a chave simétrica criada (PEM da chave pública como secret)
10. Enviar e acessar o painel admin
11. Deletar Carlos via `/admin/delete?username=carlos`

## Payload / Exploit
```
// Fluxo de conversão da chave:
1. JWK do servidor → importar no JWT Editor
2. "Copy Public Key as PEM" → texto PEM
3. Base64(PEM) → valor k da chave simétrica
```

```json
// Header JWT forjado
{"alg": "HS256", "typ": "JWT"}

// Payload
{"sub": "administrator", "iat": 1234567890}

// Assinado com HMAC-SHA256(token, Base64(chave_publica_PEM))
```

## Por que funciona
```
Servidor espera: verify(token, publicKey)  [RS256]
Recebe:          verify(token, publicKey)  [HS256]
Biblioteca usa:  HMAC(token, publicKey) == assinatura  ← SUCESSO
```

O servidor chama `jwt.verify(token, publicKey)` sem fixar o algoritmo. Para RS256, a `publicKey` é usada como chave de verificação assimétrica. Para HS256, a mesma `publicKey` é usada como secret HMAC. Como a chave pública é publicamente disponível em `/jwks.json`, o atacante a converte para PEM, faz o Base64, usa como `k` da chave simétrica e assina um JWT com `alg: HS256`. O servidor verifica com a chave pública como HMAC secret — operação matematicamente equivalente ao que o atacante fez, resultando em verificação bem-sucedida.
