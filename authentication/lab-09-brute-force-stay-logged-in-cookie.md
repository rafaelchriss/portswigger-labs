# Lab 09 — Brute-Forcing a Stay-Logged-In Cookie

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie
**Categoria:** Authentication

## Objetivo
Fazer brute force do cookie "stay-logged-in" de Carlos para acessar sua conta sem conhecer a senha.

## Vulnerabilidade
O cookie tem estrutura previsível: `base64(username:md5(password))`. A composição é trivialmente reversível — basta decodificar o Base64 para obter o username e o hash MD5 da senha. Com uma wordlist de senhas comuns, o atacante pode gerar todos os cookies candidatos para Carlos e testá-los.

## Credenciais
- Conta própria: `wiener:peter`
- Vítima: `carlos`
- Wordlist: `auth-lab-passwords`

## Passos para resolver
1. Fazer login com `wiener:peter` marcando "Stay logged in"
2. Decodificar o cookie de Base64: `wiener:51dc30ddc473d43a6011e9ebba6ca770`
3. Confirmar que `51dc30ddc473d43a6011e9ebba6ca770` = `MD5("peter")` — estrutura confirmada: `username:md5(senha)`
4. Capturar `GET /my-account` e enviar ao Intruder com `stay-logged-in: §§` como posição
5. Configurar processamento automático de payload na aba Payloads:
   - Hash MD5 da entrada (payload processor: Hash MD5)
   - Adicionar prefixo: `carlos:` (payload processor: Add prefix)
   - Codificar em Base64 (payload processor: Base64-encode)
6. Configurar Grep-Match para detectar "Update email" na resposta (indica login bem-sucedido)
7. Executar com lista de senhas candidatas e parâmetro `id=carlos` na URL

## Payload / Exploit
```
# Estrutura do cookie gerado pelo payload processing:
Base64("carlos:md5(senha_candidata)")

# Exemplo para senha "password":
# md5("password") = 5f4dcc3b5aa765d61d8327deb882cf99
# "carlos:5f4dcc3b5aa765d61d8327deb882cf99"
# Base64 → Y2FybG9zOjVmNGRjYzNiNWFhNzY1ZDYxZDgzMjdkZWI4ODJjZjk5
```

## Por que funciona
O MD5 é um algoritmo de hash criptográfico sem salt, o que significa que a mesma senha sempre gera o mesmo hash. Com uma wordlist de senhas comuns, o atacante gera o cookie candidato para cada senha (Base64 do MD5), testa contra o endpoint de conta de Carlos, e identifica a senha correta quando o servidor retorna a página autenticada. O payload processing do Burp Intruder automatiza toda a cadeia de transformação: senha → MD5 → prefixo carlos: → Base64.
