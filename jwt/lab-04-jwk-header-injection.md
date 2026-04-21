# Lab 04 — JWT Authentication Bypass via JWK Header Injection

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jwk-header-injection
**Categoria:** JWT

## Objetivo
Embedar uma chave pública RSA própria no parâmetro `jwk` do header JWT para forjar um token assinado e acessar o painel de admin para deletar Carlos.

## Vulnerabilidade
O servidor usa qualquer chave embedida no parâmetro `jwk` do header JWT sem validar se a chave pertence a um conjunto confiável. O padrão JWK permite que a chave pública seja referenciada inline no header — implementações vulneráveis confiam nessa chave sem whitelist.

## Credenciais
- Conta própria: `wiener:peter`

## Passos para resolver
1. Instalar JWT Editor Extension no Burp Suite (BApp Store)
2. Fazer login com `wiener:peter`
3. Na aba "JWT Editor Keys": gerar novo par de chaves RSA (2048 bits)
4. Capturar `GET /my-account` e enviar ao Repeater
5. Alterar o path para `/admin`
6. Na aba "JSON Web Token" do Repeater, editar o payload:
   ```json
   {"sub": "administrator"}
   ```
7. Clicar em "Attack" > "Embedded JWK" — o JWT Editor assina com a chave RSA gerada e embeda a chave pública correspondente no header `jwk`
8. Enviar a requisição — o servidor usa a chave embedida para verificar e aceita
9. Executar `/admin/delete?username=carlos`

## Payload / Exploit
```json
// Header JWT resultante do ataque "Embedded JWK"
{
  "alg": "RS256",
  "jwk": {
    "kty": "RSA",
    "e": "AQAB",
    "kid": "GERADO_PELO_ATACANTE",
    "n": "CHAVE_PUBLICA_RSA_DO_ATACANTE"
  }
}

// Payload
{
  "sub": "administrator"
}

// Assinado com a chave RSA privada correspondente ao jwk embedado
```

## Por que funciona
O parâmetro `jwk` no header JWT foi projetado para facilitar a distribuição de chaves públicas. Implementações vulneráveis extraem a chave do `jwk` e a usam para verificar a assinatura do mesmo token — sem questionar de onde veio a chave. O atacante gera um par de chaves RSA próprio, assina o JWT com a chave privada e embeda a chave pública no header. O servidor extrai a chave pública do `jwk`, verifica a assinatura e conclui que o token é válido — sem saber que a chave veio do próprio atacante.
