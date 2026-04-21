# Web Cache Deception — PortSwigger Labs

Web Cache Deception (WCD) é uma vulnerabilidade onde o atacante engana o cache para armazenar respostas contendo dados sensíveis de outro usuário. O atacante faz a vítima acessar uma URL manipulada, o cache armazena a resposta autenticada dela, e o atacante acessa o cache para roubar os dados.

## Índice de Labs

| # | Lab | Nível | Técnica Principal |
|---|-----|-------|-------------------|
| 01 | [Exploiting Path Mapping for Web Cache Deception](lab-01-path-mapping.md) | Apprentice | `/my-account/fake.js` — path mapping REST-style |
| 02 | [Exploiting Path Delimiters for Web Cache Deception](lab-02-path-delimiters.md) | Practitioner | Delimitadores divergentes entre servidor e cache |
| 03 | [Exploiting Origin Server Normalization for Web Cache Deception](lab-03-origin-server-normalization.md) | Practitioner | Servidor normaliza path traversal, cache não |
| 04 | [Exploiting Cache Server Normalization for Web Cache Deception](lab-04-cache-server-normalization.md) | Practitioner | Cache normaliza path traversal, servidor não |
| 05 | [Exploiting Exact-Match Cache Rules for Web Cache Deception](lab-05-exact-match-cache-rules.md) | Expert | Headers `X-Original-URL` / `X-Rewrite-URL` |

## Fluxo de Ataque Geral

```
1. Atacante descobre endpoint sensível: /my-account
2. Atacante cria URL manipulada: /my-account/fake.js (ou similar)
3. Atacante envia o link para a vítima via engenharia social
4. Vítima (autenticada) acessa a URL → servidor retorna dados reais da conta
5. Cache armazena a resposta (detecta extensão .js = estático)
6. Atacante acessa a mesma URL → recebe dados da vítima do cache
```

## Metodologia de Teste WCD

```
1. Identificar endpoints com dados sensíveis (autenticação necessária)
2. Testar sufixos de extensão estática: /my-account/x.js
3. Testar delimitadores: /my-account;x.js, /my-account?x.js
4. Testar normalizações: /static/../my-account, /my-account/..%2fstatic/x.js
5. Confirmar via X-Cache: hit
6. Entregar URL para vítima → aguardar visita → coletar do cache
```

## Headers HTTP Relevantes

```
X-Cache: miss              → servidor respondeu diretamente
X-Cache: hit               → resposta veio do cache
Cache-Control: max-age=30  → resposta pode ser cacheada por 30s
Vary: Cookie               → cache diferencia por cookie (mais seguro)
Age: 45                    → a resposta está em cache há 45 segundos
```
