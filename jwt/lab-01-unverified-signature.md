# Lab 01 — JWT Authentication Bypass via Unverified Signature

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature
**Categoria:** JWT

## Objetivo
Modificar o JWT para acessar o painel `/admin` e deletar Carlos.

## Vulnerabilidade
O servidor não valida a assinatura do JWT — usa a biblioteca `decode()` em vez de `verify()`. Qualquer modificação no payload é aceita sem verificação de integridade, desde que o formato JWT esteja correto.

## Credenciais
- Conta própria: `wiener:peter`

## Passos para resolver
1. Fazer login com `wiener:peter`
2. Localizar o cookie de sessão JWT no histórico do Burp
3. Enviar `GET /my-account` ao Repeater e alterar o path para `/admin`
4. Na aba "JSON Web Token" do Repeater (com JWT Editor instalado), editar o payload:
   ```json
   {"sub": "administrator"}
   ```
5. Enviar a requisição sem alterar a assinatura — o servidor aceita sem verificar
6. Localizar o link `/admin/delete?username=carlos` na resposta e executar a requisição

## Payload / Exploit
```json
// Payload modificado (header e assinatura permanecem inalterados)
{
  "sub": "administrator",
  "iat": 1234567890
}
```

```
// Requisição final
GET /admin/delete?username=carlos HTTP/1.1
Cookie: session=HEADER.PAYLOAD_MODIFICADO.ASSINATURA_ORIGINAL
```

## Por que funciona
A biblioteca JWT oferece dois métodos: `verify()` valida a assinatura criptográfica antes de retornar o payload; `decode()` apenas decodifica o Base64 sem nenhuma verificação. Quando o servidor usa `decode()`, não há garantia de integridade — o payload pode ser modificado livremente. A assinatura original permanece válida para o conteúdo original, mas o servidor nem verifica isso. Qualquer valor no campo `sub` (subject) é aceito como identidade do usuário.
