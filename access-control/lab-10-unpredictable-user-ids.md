# Lab 10 — User ID Controlled by Request Parameter with Unpredictable User IDs

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids  
**Categoria:** Access Control

## Objetivo
Encontrar o GUID de `carlos` nos posts do blog e usá-lo para acessar a conta e obter a API key.

## Vulnerabilidade
Similar ao lab anterior, mas os usuários são identificados por GUIDs (strings longas aleatórias) em vez de nomes. Porém, os GUIDs são expostos nos posts de blog da aplicação. GUIDs não são segurança — se eles são expostos em qualquer parte da aplicação (posts públicos, comentários, URLs), a "imprevisibilidade" é eliminada e o IDOR continua explorável.

## Credenciais
- Usuário: `wiener:peter`

## Passos para resolver
1. Faça login como `wiener:peter`.
2. Observe que a URL da página "My Account" usa um GUID: `GET /my-account?id=f2c1a8b3-4d5e-6f7a-8b9c-0d1e2f3a4b5c`.
3. Navegue pelos posts do blog na página inicial. Procure por posts escritos por `carlos`.
4. Clique no nome do autor `carlos` em qualquer post ou observe o HTML da página — o link para o perfil de `carlos` contém o GUID dele.
5. Copie o GUID de `carlos`.
6. Acesse a conta de `carlos` usando o GUID encontrado.
7. A API key de `carlos` será exibida — submeta-a como resposta.

## Requisições HTTP chave
HTML do blog com o GUID exposto:
```html
<a href="/blogs?userId=e3b0c44298fc1c149afb">carlos</a>
```

Requisição para acessar a conta de carlos:
```http
GET /my-account?id=[GUID-do-carlos] HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
```

## Por que funciona
A aplicação assume que GUIDs são suficientemente aleatórios para servir como controle de acesso (security through obscurity). Porém, os mesmos GUIDs são expostos publicamente nos posts do blog quando o autor é listado. Um atacante pode coletar o GUID de qualquer usuário que tenha postado no blog e usar esse GUID para acessar o perfil correspondente — contornando completamente a "imprevisibilidade" pretendida.
