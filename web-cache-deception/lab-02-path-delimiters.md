# Lab 02 — Exploiting Path Delimiters for Web Cache Deception

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters  
**Categoria:** Web Cache Deception

## Objetivo

Identificar um caractere delimitador que o servidor interpreta como separador de parâmetro (ignorando o restante da URL) mas que o cache trata como parte do caminho, permitindo cachear a resposta autenticada.

## Vulnerabilidade

O servidor e o cache interpretam delimitadores de URL de forma diferente. Por exemplo, o servidor pode tratar `;` como delimitador de parâmetro (ignorando tudo após), enquanto o cache trata `;fake.js` como parte do caminho e aplica sua regra de cache baseada na extensão `.js`.

## Passos para resolver

1. Faça login com `wiener:peter`
2. Teste diferentes caracteres delimitadores adicionando sufixo estático à URL de conta:
   - `/my-account;fake.js`
   - `/my-account?fake.js`
   - `/my-account#fake.js`
   - `/my-account%23fake.js`
   - `/my-account%3bfake.js`
3. Para cada variação, verifique:
   - Se a resposta é idêntica à de `/my-account` (servidor ignora o sufixo)
   - Se os cabeçalhos indicam que o cache está armazenando (`X-Cache: hit` na segunda requisição)
4. Use o Burp Intruder para testar a lista completa de delimitadores:
   - **IMPORTANTE:** Desabilite URL encoding automático no Intruder (Payload encoding → desmarcar)
5. Quando encontrar o delimitador correto que faz o cache armazenar:
   - Envie a URL manipulada para a vítima via exploit server
6. Acesse a URL após a vítima visitar → obtenha os dados do cache

## Payload / Arquivo malicioso

Lista de delimitadores para testar com Burp Intruder:

```
;
?
#
%23  (#)
%3b  (;)
%09  (tab)
%0a  (newline)
%0d  (carriage return)
%00  (null byte)
%2f  (/)
%26  (&)
```

Exemplo de URL maliciosa com delimitador `;`:

```
/my-account;fake.js
```

Exploit para entregar à vítima:

```html
<script>location='/my-account;fake.js'</script>
```

## Por que funciona

Cada componente da stack (servidor de aplicação, servidor de cache, balanceador de carga) implementa seu próprio parser de URL com interpretações diferentes de caracteres especiais. Quando existe discordância — o servidor interpreta `;` como fim do path e ignora o sufixo, mas o cache o vê como parte integral da URL e aplica regra de cache baseada na extensão — o atacante pode explorar essa diferença para fazer o cache armazenar respostas autenticadas que seriam inacessíveis normalmente.
