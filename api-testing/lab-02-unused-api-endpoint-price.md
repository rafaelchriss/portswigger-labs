# Lab 02 — Finding and Exploiting an Unused API Endpoint

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint  
**Categoria:** API Testing

## Objetivo
Descobrir um método HTTP não documentado (`PATCH`) em um endpoint de preços e usá-lo para alterar o preço da jaqueta de couro para $0, depois comprá-la.

## Vulnerabilidade
O endpoint `/api/products/1/price` aceita o método `PATCH` (para atualização de preços) além do `GET` exibido na interface. Essa funcionalidade foi implementada para administração mas não foi protegida por verificação de autorização — qualquer usuário autenticado pode alterar preços. A resposta ao método `OPTIONS` revela todos os métodos aceitos.

## Passos para resolver
1. Acesse o lab e clique em um produto. No histórico do Proxy, observe requisições para `/api/products/1/price`.
2. Envie a requisição para o Repeater.
3. **Descoberta de métodos:** Mude o método para `OPTIONS`:
   ```
   OPTIONS /api/products/1/price HTTP/1.1
   ```
   Resposta inclui `Allow: GET, PATCH` — PATCH disponível mas não exposto na interface.
4. Faça login com `wiener:peter`.
5. Tente `PATCH /api/products/1/price` sem body — erro pedindo `Content-Type: application/json`.
6. Adicione o header e body corretos.
7. Resposta 200 OK confirma que o preço foi alterado para $0.00.
8. Recarregue a página do produto, adicione ao carrinho e finalize a compra.

## Payload / Script

**Descoberta de métodos via OPTIONS:**
```
OPTIONS /api/products/1/price HTTP/2
Host: SEU-LAB-ID.web-security-academy.net
Cookie: session=SEU-SESSION-COOKIE
```
Resposta esperada: `Allow: GET, PATCH`

**Alteração de preço para $0:**
```
PATCH /api/products/1/price HTTP/2
Host: SEU-LAB-ID.web-security-academy.net
Cookie: session=SEU-SESSION-COOKIE
Content-Type: application/json

{"price": 0}
```

**Fuzzing de métodos HTTP com Burp Intruder:**
Wordlist interna: "HTTP verbs"
Testar: `GET, POST, PUT, PATCH, DELETE, OPTIONS, HEAD, TRACE, CONNECT`

## Por que funciona
O protocolo HTTP define múltiplos métodos (verbos) para o mesmo recurso. `GET` retorna dados, `POST` cria, `PUT`/`PATCH` atualizam, `DELETE` remove. O servidor implementou `PATCH /api/products/1/price` para atualizações administrativas de preços, mas não implementou verificação de autorização nesse endpoint — só exclui o método da interface web. O método `OPTIONS` retorna os métodos aceitos por um endpoint sem executar nenhuma ação, revelando a existência do `PATCH`. Com o `Content-Type: application/json` correto e um body JSON válido, o PATCH é executado com sucesso para qualquer usuário autenticado.
