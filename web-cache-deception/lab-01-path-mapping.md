# Lab 01 — Exploiting Path Mapping for Web Cache Deception

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-mapping  
**Categoria:** Web Cache Deception

## Objetivo

Enganar o cache para armazenar a resposta autenticada de Carlos contendo sua API key, explorando o fato de que o servidor trata `/my-account/qualquer-coisa` como `/my-account`.

## Vulnerabilidade

O servidor usa REST-style path mapping: qualquer sufixo após `/my-account/` é ignorado e a resposta é a mesma que `/my-account`. O cache, ao ver `/my-account/fake.js`, aplica sua regra de cache para arquivos estáticos `.js` e armazena a resposta autenticada como se fosse conteúdo público.

## Passos para resolver

1. Faça login com `wiener:peter`
2. Acesse `/my-account` e observe que a página contém informações sensíveis (API key)
3. Teste o path mapping: acesse `/my-account/fake.js`
   - Verifique se a resposta é idêntica à de `/my-account`
   - Observe o cabeçalho `X-Cache: miss` na primeira requisição
4. Acesse `/my-account/fake.js` uma segunda vez → `X-Cache: hit` confirma que o cache está armazenando
5. Entregue o link para a vítima via exploit server:
   ```html
   <script>location='/my-account/fake.js'</script>
   ```
6. Use o painel "Deliver exploit to victim"
7. Acesse `/my-account/fake.js` como atacante — a resposta do cache conterá os dados de Carlos
8. Extraia a API key e submeta

## Payload / Arquivo malicioso

Exploit no servidor para redirecionar a vítima:

```html
<script>location='/my-account/fake.js'</script>
```

URL maliciosa que o cache armazenará:

```
/my-account/fake.js
```

Cabeçalhos para monitorar:

```
X-Cache: miss    → servidor respondeu diretamente (ainda não está em cache)
X-Cache: hit     → resposta veio do cache (exploração funcionou)
Cache-Control: max-age=30   → indica que a resposta pode ser cacheada
```

## Por que funciona

O cache decide o que armazenar com base na URL da requisição. Ao ver `/my-account/fake.js`, aplica sua regra "armazenar arquivos `.js`" sem saber que o servidor ignora o sufixo. O servidor retorna os dados reais da conta autenticada de Carlos. O cache armazena essa resposta sensível e a serve para qualquer um que acesse a mesma URL — incluindo o atacante não autenticado.
