# Lab 10 — Infinite Money Logic Flaw

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-infinite-money  
**Categoria:** Business Logic

## Objetivo
Automatizar o ciclo de compra e resgate de gift cards até acumular crédito suficiente para comprar a jaqueta ($1337.00).

## Vulnerabilidade
A aplicação permite comprar gift cards de $10 por $7 (usando um cupom de 30% de desconto do newsletter). O gift card pode ser resgatado por $10 de crédito. Isso cria um ciclo lucrativo: gastar $7 para ganhar $10, gerando $3 de lucro por iteração. Uma promoção legítima (desconto de 30% em gift cards) combinada com a possibilidade de resgatar gift cards cria um ciclo econômico exploitável.

## Credenciais
- Usuário: `wiener:peter`
- Crédito inicial: $100

## Passos para resolver

### Fase 1: Entender o ciclo manualmente
1. Faça login como `wiener:peter`.
2. Role a página inicial até o final e inscreva-se no newsletter para obter o cupom `SIGNUP30`.
3. Adicione o produto "Gift Card" ($10.00) ao carrinho.
4. Vá ao carrinho, aplique o cupom `SIGNUP30` (30% de desconto → gift card por $7.00).
5. Finalize a compra. Note o código do gift card na confirmação do pedido.
6. Acesse "My Account" e resgate o gift card — você recebe $10.00 de crédito.
7. Resultado: gastou $7, ganhou $10 → lucro de $3 por ciclo.

### Fase 2: Configurar o Macro no Burp Suite
8. Acesse Burp Suite > Settings > Sessions > Session Handling Rules > Add.
9. Defina o escopo para incluir o lab atual.
10. Em "Rule Actions", adicione "Run a macro".
11. Crie um novo macro selecionando as seguintes requisições do histórico proxy na ordem:
    1. `POST /cart` — adicionar gift card ao carrinho
    2. `POST /cart/coupon` — aplicar cupom SIGNUP30
    3. `POST /cart/checkout` — fazer checkout
    4. `GET /cart/order-confirmation?order-confirmed=true` — confirmar pedido
    5. `POST /gift-card` — resgatar gift card
12. Para a requisição `GET /cart/order-confirmation`, configure em "Parameter Handling" para extrair o código do gift card da resposta.
13. Para a requisição `POST /gift-card`, configure para usar o código extraído na etapa anterior.
14. Teste o macro clicando em "Test macro" e verifique que o ciclo completo funciona.

### Fase 3: Automatizar com Intruder
15. Navegue para `GET /my-account` no histórico do proxy e envie para o Burp Intruder.
16. No Intruder:
    - Tipo de ataque: Sniper
    - Payload: "Null payloads" → Gerar **412 payloads** (412 × $3 = $1.236, somado ao crédito inicial $100 = $1.336+)
    - Pool de recursos: **1 requisição concorrente** (requisições devem ser sequenciais para garantir a ordem)
17. Inicie o ataque e aguarde a conclusão.
18. Ao terminar, você terá crédito suficiente. Adicione a jaqueta ao carrinho e finalize a compra.

## Requisições HTTP chave
Macro — 5 requisições em sequência:
```http
POST /cart HTTP/1.1
productId=[id-do-gift-card]&redir=PRODUCT&quantity=1

POST /cart/coupon HTTP/1.1
csrf=[token]&coupon=SIGNUP30

POST /cart/checkout HTTP/1.1
csrf=[token]

GET /cart/order-confirmation?order-confirmed=true HTTP/1.1

POST /gift-card HTTP/1.1
csrf=[token]&gift-card=[codigo-extraido-da-resposta-anterior]
```

## Por que funciona
O design de negócio não considerou que o mesmo item (gift card) poderia ser comprado com desconto e revendido (resgatado) repetidamente em um ciclo fechado. A promoção foi criada para atrair novos clientes, mas não tem limite de uso por transação ou verificação de que o gift card comprado não foi obtido com desconto. Cada ciclo gera $3 de lucro líquido, e com 412 iterações automatizadas via macro do Burp, o crédito acumulado ultrapassa o preço da jaqueta.
