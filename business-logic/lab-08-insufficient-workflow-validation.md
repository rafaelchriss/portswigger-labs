# Lab 08 — Insufficient Workflow Validation

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation  
**Categoria:** Business Logic

## Objetivo
Pular a etapa de pagamento e confirmar um pedido da jaqueta cara sem ter fundos suficientes.

## Vulnerabilidade
O fluxo de compra tem etapas distintas: adicionar ao carrinho → checkout → pagamento → confirmação. A aplicação não valida se as etapas anteriores foram realmente concluídas com sucesso antes de processar a confirmação do pedido. É possível pular diretamente para a etapa de confirmação. Cada etapa do workflow deve validar que as etapas anteriores foram completadas com sucesso.

## Credenciais
- Usuário: `wiener:peter`
- Crédito disponível: $100

## Passos para resolver
1. Faça login como `wiener:peter`.
2. Adicione um produto barato ao carrinho (que você pode pagar com $100).
3. Finalize a compra do produto barato. Observe as requisições no histórico do Burp Proxy:
   - `POST /cart/checkout` — processa o pagamento
   - `GET /cart/order-confirmation?order-confirmed=true` — confirmação do pedido
4. Envie a requisição `GET /cart/order-confirmation?order-confirmed=true` ao Burp Repeater.
5. Esvazie o carrinho e adicione a jaqueta cara ($1337.00).
6. Tente fazer checkout — você receberá um erro como `GET /cart?err=INSUFFICIENT_FUNDS`.
7. No Burp Repeater, reenvie a requisição de confirmação que você salvou anteriormente.
8. O servidor processará a confirmação sem verificar se o pagamento foi realizado com sucesso.
9. O pedido da jaqueta será confirmado e o lab será resolvido.

## Requisições HTTP chave
Requisição de confirmação salva (do pedido legítimo anterior):
```http
GET /cart/order-confirmation?order-confirmed=true HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[seu-cookie]
```

## Por que funciona
O servidor trata a requisição de confirmação como uma etapa independente e autossuficiente. Quando recebe `GET /cart/order-confirmation?order-confirmed=true`, processa o pedido atual do carrinho sem verificar se o pagamento (etapa anterior) foi executado com sucesso para esse pedido específico. A aplicação deveria usar um token de transação único por checkout, validar o estado do fluxo de pagamento no servidor e marcar pedidos como "pagamento pendente" até o processamento financeiro ser confirmado.
