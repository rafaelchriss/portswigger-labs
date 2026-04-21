# Lab 04 — Flawed Enforcement of Business Rules

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-flawed-enforcement-of-business-rules  
**Categoria:** Business Logic

## Objetivo
Usar os dois cupons alternadamente para reduzir o preço da jaqueta o suficiente para comprá-la com o crédito disponível ($100).

## Vulnerabilidade
A aplicação tem dois cupons de desconto: `NEWCUST5` (dado ao se cadastrar no newsletter) e `SIGNUP30` (dado ao se registrar). A regra de negócio impede usar o mesmo cupom duas vezes consecutivas, mas não impede alternar entre os dois cupons indefinidamente. A lógica de negócio precisa verificar o histórico completo de uso, não apenas a última aplicação.

## Credenciais
- Usuário: `wiener:peter`
- Crédito disponível: $100

## Passos para resolver
1. Faça login como `wiener:peter`.
2. Role até o final da página inicial e cadastre-se no newsletter para obter o cupom `NEWCUST5`.
3. Acesse a página da jaqueta e adicione ao carrinho.
4. Acesse o carrinho e aplique o cupom `NEWCUST5` — desconto de $5.
5. Em seguida, aplique o cupom `SIGNUP30` — desconto de 30%.
6. Tente aplicar `NEWCUST5` novamente — será aceito novamente (a aplicação só bloqueia o mesmo cupom consecutivo).
7. Aplique `SIGNUP30` novamente.
8. Continue alternando os cupons (`NEWCUST5` → `SIGNUP30` → `NEWCUST5` → `SIGNUP30` ...) até o preço cair abaixo de $100.
9. Finalize a compra com o crédito disponível.

### Número de alternâncias necessárias
Cada ciclo completo (NEWCUST5 + SIGNUP30) reduz o preço. Continue até o total ser inferior ao crédito disponível ($100).

## Requisições HTTP chave
Aplicar cupom NEWCUST5:
```http
POST /cart/coupon HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[seu-cookie]
Content-Type: application/x-www-form-urlencoded

csrf=[token]&coupon=NEWCUST5
```

Aplicar cupom SIGNUP30:
```http
POST /cart/coupon HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[seu-cookie]
Content-Type: application/x-www-form-urlencoded

csrf=[token]&coupon=SIGNUP30
```

## Por que funciona
A aplicação armazena apenas o "último cupom usado" para evitar duplicatas consecutivas. A verificação é: "o cupom atual é igual ao cupom anterior?" — se sim, rejeita; se não, aceita. Alternando entre dois cupons diferentes, a verificação nunca é acionada porque cada aplicação é sempre de um cupom diferente do anterior. O controle correto seria verificar se o cupom já foi usado alguma vez (não apenas consecutivamente) durante aquela sessão de compra.
