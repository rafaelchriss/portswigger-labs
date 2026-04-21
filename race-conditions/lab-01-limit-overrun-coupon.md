# Lab 01 — Limit Overrun Race Conditions

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/race-conditions/lab-race-conditions-limit-overrun  
**Categoria:** Race Conditions

## Objetivo
Aplicar um cupom de desconto múltiplas vezes de forma paralela para comprar a jaqueta de couro (que normalmente custa mais do que o saldo disponível).

## Vulnerabilidade
O endpoint `POST /cart/coupon` verifica se o cupom já foi aplicado antes de aplicá-lo, mas a verificação e a aplicação não são atômicas. Durante a "race window" — o intervalo entre a verificação e a escrita no banco — múltiplas requisições paralelas passam pela verificação antes de qualquer uma ter sido registrada como aplicada, resultando em múltiplas aplicações do mesmo cupom.

## Passos para resolver
1. Faça login com `wiener:peter`. Adicione qualquer item ao carrinho.
2. Aplique o código de desconto `PROMO20`. Capture a requisição `POST /cart/coupon`. Envie para o Repeater.
3. Tente aplicar o cupom duas vezes sequencialmente — a segunda retorna "Coupon already applied".
4. Crie 19 cópias da requisição no mesmo grupo de abas do Repeater (total: 20 abas).
5. Selecione **"Send group (parallel)"** — single-packet attack simultâneo.
6. Verifique o carrinho — o desconto foi aplicado múltiplas vezes.
7. Adicione a jaqueta de couro (`productId=1`) ao carrinho.
8. Repita o ataque paralelo com a jaqueta no carrinho.
9. Se o total for menor que o saldo ($100), finalize a compra.

## Payload / Script

**Turbo Intruder — alternativa ao Repeater:**
```python
def queueRequests(target, wordlists):
    engine = RequestEngine(
        endpoint=target.endpoint,
        concurrentConnections=1,
        engine=Engine.BURP2
    )
    for i in range(20):
        engine.queue(target.req, gate='race1')
    engine.openGate('race1')

def handleResponse(req, interesting):
    table.add(req)
```

**Requisição base (ajustar cookies/session):**
```
POST /cart/coupon HTTP/2
Host: SEU-LAB-ID.web-security-academy.net
Cookie: session=SEU-SESSION-COOKIE
Content-Type: application/x-www-form-urlencoded

csrf=SEU-CSRF-TOKEN&coupon=PROMO20
```

## Por que funciona
A lógica de validação do cupom segue o padrão inseguro "check-then-act":
1. Verificar se cupom já foi usado → NÃO
2. Aplicar desconto
3. Marcar cupom como usado

O single-packet attack (HTTP/2) envia todas as 20 requisições em um único pacote TCP, fazendo com que o servidor as receba e comece a processar quase simultaneamente. Como a verificação do passo 1 ocorre antes de qualquer thread ter chegado ao passo 3, todas as threads passam na verificação e aplicam o desconto. A janela de corrida (race window) é o tempo entre a verificação e a atualização do banco de dados.
