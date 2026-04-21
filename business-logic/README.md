# Business Logic Labs — PortSwigger Web Security Academy

Writeups completos dos labs de vulnerabilidades de lógica de negócio, cobrindo manipulação de preços, integer overflow, bypass de autenticação, ciclos econômicos exploitáveis e oráculos criptográficos.

**Referência oficial:** https://portswigger.net/web-security/logic-flaws

---

## Índice de Labs

| # | Arquivo | Nome do Lab | Nível | Técnica Principal | Objetivo |
|---|---------|-------------|-------|-------------------|----------|
| 01 | [lab-01-excessive-trust-client-side.md](lab-01-excessive-trust-client-side.md) | Excessive Trust in Client-Side Controls | Apprentice | Alterar parâmetro price=1 | Comprar jaqueta |
| 02 | [lab-02-high-level-logic-vulnerability.md](lab-02-high-level-logic-vulnerability.md) | High-Level Logic Vulnerability | Apprentice | Quantidade negativa no carrinho | Comprar jaqueta |
| 03 | [lab-03-inconsistent-security-controls.md](lab-03-inconsistent-security-controls.md) | Inconsistent Security Controls | Apprentice | Atualizar email para @dontwannacry.com | Delete carlos |
| 04 | [lab-04-flawed-business-rules.md](lab-04-flawed-business-rules.md) | Flawed Enforcement of Business Rules | Apprentice | Alternar cupons NEWCUST5/SIGNUP30 | Comprar jaqueta |
| 05 | [lab-05-low-level-logic-flaw.md](lab-05-low-level-logic-flaw.md) | Low-Level Logic Flaw | Practitioner | Integer overflow no preço (323 reqs) | Comprar jaqueta |
| 06 | [lab-06-inconsistent-handling-exceptional-input.md](lab-06-inconsistent-handling-exceptional-input.md) | Inconsistent Handling of Exceptional Input | Practitioner | Email truncado para domínio corporativo | Delete carlos |
| 07 | [lab-07-weak-isolation-dual-use.md](lab-07-weak-isolation-dual-use.md) | Weak Isolation on Dual-Use Endpoint | Practitioner | Remover current-password + username=administrator | Delete carlos |
| 08 | [lab-08-insufficient-workflow-validation.md](lab-08-insufficient-workflow-validation.md) | Insufficient Workflow Validation | Practitioner | Reenviar order-confirmation sem pagar | Comprar jaqueta |
| 09 | [lab-09-authentication-bypass-flawed-state-machine.md](lab-09-authentication-bypass-flawed-state-machine.md) | Authentication Bypass via Flawed State Machine | Practitioner | Descartar requisição POST /role-selector | Delete carlos |
| 10 | [lab-10-infinite-money-logic-flaw.md](lab-10-infinite-money-logic-flaw.md) | Infinite Money Logic Flaw | Practitioner | Macro Burp: ciclo gift card (412 iterações) | Comprar jaqueta |
| 11 | [lab-11-authentication-bypass-encryption-oracle.md](lab-11-authentication-bypass-encryption-oracle.md) | Authentication Bypass via Encryption Oracle | Expert | Manipulação de blocos CBC + 9 bytes padding | Delete carlos |

---

## Distribuição por Nível

| Nível | Quantidade | Labs |
|-------|-----------|------|
| Apprentice | 4 | 01, 02, 03, 04 |
| Practitioner | 6 | 05, 06, 07, 08, 09, 10 |
| Expert | 1 | 11 |

---

## Payloads de Referência Rápida

```
price=1
quantity=-130  (ou outro valor negativo calculado)
email=qualquercoisa@dontwannacry.com
Cupons: NEWCUST5 e SIGNUP30 (alternar indefinidamente)
Integer overflow: 323 requisições com quantity=99 no Burp Intruder, 1 thread
Email truncado: 238 'a' + @dontwannacry.com + .exploit-server.net (total > 255 chars)
POST /my-account/change-password: username=administrator&new-password-1=hacker123&new-password-2=hacker123  (sem current-password)
GET /cart/order-confirmation?order-confirmed=true  (reenviar após adicionar jaqueta)
Descartar POST /role-selector no Burp Intercept
Macro Burp: 412 iterações, 1 thread concorrente
CBC: padding de 9 bytes + remover primeiros 32 bytes do ciphertext
```
