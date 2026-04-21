# Lab 05 — Low-Level Logic Flaw

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-low-level  
**Categoria:** Business Logic

## Objetivo
Explorar o overflow de inteiro para fazer o total do carrinho ficar negativo e depois ajustá-lo para um valor entre $0.01 e $100.00, comprando a jaqueta.

## Vulnerabilidade
A aplicação usa um inteiro de 32 bits com sinal para armazenar o preço total do carrinho. Ao adicionar quantidades suficientes de um produto caro, o valor ultrapassa o máximo permitido (`2.147.483.647`) e ocorre um overflow aritmético, fazendo o preço "girar" para valores negativos. O servidor não valida se o total acumulado ultrapassa os limites do tipo de dado.

## Credenciais
- Usuário: `wiener:peter`
- Crédito disponível: $100

## Passos para resolver
1. Faça login como `wiener:peter`.
2. Adicione 1 unidade da jaqueta ao carrinho e intercepte a requisição.
3. No Burp Intruder, configure para enviar repetidamente a requisição com `quantity=99`:
   - Tipo: Sniper
   - Payload: "Null payloads" com valor fixo `99`
   - Configure para enviar **323 requisições** (número necessário para overflow)
   - Pool de recursos: **1 requisição concorrente** (para garantir consistência)
4. Execute o ataque. Monitore o total do carrinho. Após as 323 requisições, o preço total ultrapassará `2.147.483.647` e se tornará negativo.
5. O total agora está em torno de `-$2.1 bilhões`. Você precisa ajustá-lo para ficar entre $0.01 e $100.
6. Adicione um produto barato (ex: "Sprout More Brain Power" a $2.32) em quantidades calculadas para compensar o valor negativo e trazer o total para dentro do crédito disponível:
   - Calcule: `(-valor_negativo_atual) / preco_produto_barato = quantidade_necessaria`
7. Quando o total estiver entre $0.01 e $100.00, finalize a compra.

## Requisições HTTP chave
Requisição para Burp Intruder (323 vezes com quantity=99):
```http
POST /cart HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[seu-cookie]
Content-Type: application/x-www-form-urlencoded

productId=1&redir=PRODUCT&quantity=99
```

Após o overflow, adicionar produto barato para ajuste:
```http
POST /cart HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[seu-cookie]
Content-Type: application/x-www-form-urlencoded

productId=2&redir=PRODUCT&quantity=[quantidade-calculada]
```

## Por que funciona
Tipos inteiros de 32 bits com sinal têm um valor máximo de `2.147.483.647`. Ao somar iterativamente o preço da jaqueta (133700 centavos) 323 vezes com `quantity=99`, o acumulador ultrapassa esse limite e "gira" para o valor mínimo negativo (`-2.147.483.648`), continuando a partir daí. Isso é um integer overflow clássico. A aplicação deveria usar tipos de ponto flutuante, inteiros de 64 bits ou validar o total a cada operação.
