# Race Conditions — Índice de Labs

Race conditions ocorrem quando operações não atômicas são executadas concorrentemente. O single-packet attack (HTTP/2) é a principal técnica, eliminando jitter de rede ao enviar múltiplas requisições em um único pacote TCP.

| # | Arquivo | Nome | Nível | Tipo |
|---|---------|------|-------|------|
| 01 | [lab-01-limit-overrun-coupon.md](lab-01-limit-overrun-coupon.md) | Limit Overrun Race Conditions | Practitioner | Cupom aplicado múltiplas vezes |
| 02 | [lab-02-multi-endpoint-checkout.md](lab-02-multi-endpoint-checkout.md) | Multi-Endpoint Race Conditions | Practitioner | Adicionar item durante checkout |
| 03 | [lab-03-single-endpoint-email-collision.md](lab-03-single-endpoint-email-collision.md) | Single-Endpoint Race Conditions | Practitioner | Colisão de email durante troca |
| 04 | [lab-04-bypass-rate-limit-login.md](lab-04-bypass-rate-limit-login.md) | Bypassing Rate Limits via Race Conditions | Practitioner | Brute force de login paralelo |
| 05 | [lab-05-partial-construction-token.md](lab-05-partial-construction-token.md) | Partial Construction Race Conditions | Practitioner | Token null durante criação de usuário |
| 06 | [lab-06-time-sensitive-password-reset.md](lab-06-time-sensitive-password-reset.md) | Exploiting Time-Sensitive Vulnerabilities | Practitioner | Tokens gerados por timestamp |
| 07 | [lab-07-hidden-multi-step-mfa-bypass.md](lab-07-hidden-multi-step-mfa-bypass.md) | Hidden Multi-Step Sequences | Practitioner | Bypass de MFA via janela de estado |
| 08 | [lab-08-race-condition-payments.md](lab-08-race-condition-payments.md) | Race Condition em Pagamentos | Practitioner | Adicionar item durante processamento |

## Template Turbo Intruder — Single-Packet Attack

```python
def queueRequests(target, wordlists):
    engine = RequestEngine(
        endpoint=target.endpoint,
        concurrentConnections=1,      # HTTP/2: 1 conexão para single-packet
        engine=Engine.BURP2           # Força HTTP/2
    )
    for i in range(20):
        engine.queue(target.req, gate='1')
    engine.openGate('1')

def handleResponse(req, interesting):
    table.add(req)
```

## Tipos de Race Conditions

| Tipo | Mecanismo | Impacto |
|---|---|---|
| Limit Overrun | Exceder limites via requisições paralelas | Descontos múltiplos, saques acima do saldo |
| Multi-Endpoint | Sincronizar requisições a endpoints diferentes | Comprar itens durante validação de pagamento |
| Single-Endpoint | Colisão em mesmo endpoint com valores diferentes | Troca de email entre usuários |
| Partial Construction | Explorar objeto durante criação | Bypassar verificação de email no registro |
| Time-Sensitive | Tokens baseados apenas em timestamp | Prever/clonar tokens de reset de senha |

## Configuração no Burp Repeater

1. Abra todas as requisições em abas separadas no Repeater
2. Arraste abas para o mesmo grupo
3. **"Send group (parallel)"** → single-packet attack simultâneo
4. **"Send group (separate connections)"** → benchmark sequencial para comparação
