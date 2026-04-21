# Lab 02 — Modifying Serialized Data Types

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-data-types  
**Categoria:** Insecure Deserialization

## Objetivo
Explorar comparação fraca (loose comparison `==`) do PHP para bypass de autenticação e deletar carlos.

## Vulnerabilidade
O PHP usa `==` (comparação fraca) para comparar o `access_token` do objeto com o valor no banco de dados. Em PHP, `0 == "qualquerstring"` resulta em `true` — um inteiro 0 é igual a qualquer string não-numérica quando comparados com `==`. Ao mudar o tipo do `access_token` de string para inteiro 0, qualquer token no banco será considerado válido.

## Passos para resolver
1. Faça login com `wiener:peter` e capture o cookie
2. Decodifique o cookie — objeto PHP com `access_token` como string
3. Modifique o objeto:
   - Mude `username` de `wiener` para `administrator` (ajuste o comprimento: 13 chars)
   - Mude `access_token` de tipo string (`s`) para inteiro (`i`) com valor `0`
4. O PHP comparará `i:0 == "real_access_token"` → `true`
5. Encode e substitua o cookie
6. Acesse `/admin/delete?username=carlos`

## Payload
```
O:4:"User":2:{s:8:"username";s:13:"administrator";s:12:"access_token";i:0;}
```

**Nota crítica:** Remova as aspas ao redor do valor inteiro — `i:0` e não `i:"0"`. O comprimento do username deve ser atualizado de `s:6:"wiener"` para `s:13:"administrator"`.

## Por que funciona
O operador `==` do PHP realiza coerção de tipo antes da comparação. Quando um inteiro é comparado com uma string não-numérica, o PHP converte a string para inteiro (resultando em 0) antes de comparar. Portanto, `0 == "qualquer_token_real"` é avaliado como `true`. Ao trocar o tipo do `access_token` de string (`s`) para inteiro (`i`) com valor `0`, o atacante garante que a comparação sempre retorne verdadeiro, independentemente do token real armazenado no banco de dados.
