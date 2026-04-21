# Lab 01 — Excessive Trust in Client-Side Controls

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls  
**Categoria:** Business Logic

## Objetivo
Comprar a jaqueta de couro "Lightweight l33t leather jacket" (que custa $1337.00) por um preço manipulado.

## Vulnerabilidade
A aplicação confia nos dados enviados pelo cliente (preço do produto) sem validar no servidor se esses valores correspondem aos preços reais. O preço é enviado como parâmetro na requisição de adicionar ao carrinho. Nunca confie em dados enviados pelo cliente para valores financeiros — sempre recalcule no servidor.

## Credenciais
- Usuário: `wiener:peter`
- Crédito disponível: $100

## Passos para resolver
1. Faça login como `wiener:peter`.
2. Navegue até o produto "Lightweight l33t leather jacket".
3. Clique em "Add to cart" e intercepte a requisição no Burp Suite.
4. Observe o corpo da requisição POST: `productId=1&redir=PRODUCT&quantity=1&price=133700` (preço em centavos: 133700 = $1337.00).
5. No Burp Repeater, modifique o parâmetro `price` para `1` (1 centavo = $0.01).
6. Envie a requisição. O produto será adicionado ao carrinho por $0.01.
7. Acesse o carrinho e finalize a compra — o preço exibido será $0.01.
8. Conclua o checkout. O lab será resolvido.

## Requisições HTTP chave
```http
POST /cart HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[seu-cookie]
Content-Type: application/x-www-form-urlencoded

productId=1&redir=PRODUCT&quantity=1&price=1
```

## Por que funciona
O servidor aceita o preço enviado pelo cliente sem verificar contra o preço real cadastrado no banco de dados. A aplicação usa o valor de `price` recebido diretamente para calcular o total do carrinho. O preço deveria ser determinado exclusivamente pelo servidor com base no `productId`, nunca aceito como entrada do cliente. Qualquer dado financeiro vindo do cliente é controlável e não pode ser confiável.
