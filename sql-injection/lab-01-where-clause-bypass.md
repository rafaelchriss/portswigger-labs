# Lab 01 — SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data
**Categoria:** SQL Injection

## Objetivo
Explorar uma vulnerabilidade de SQL injection no filtro de categoria de produtos para exibir todos os produtos, incluindo os não lançados.

## Vulnerabilidade
O parâmetro `category` na URL é inserido diretamente na cláusula WHERE de uma query SQL sem sanitização. A condição `released = 1` oculta produtos não lançados, mas pode ser eliminada por injeção.

A query original:
```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

## Passos para resolver
1. Abra o laboratório e observe os produtos listados em qualquer categoria (ex: "Gifts").
2. Observe a URL: `https://lab-id.web-security-academy.net/filter?category=Gifts`
3. Modifique o valor do parâmetro `category` diretamente na URL ou via Burp Suite Repeater.
4. Injete o payload abaixo no parâmetro `category`.
5. Envie a requisição e observe que todos os produtos (incluindo os não lançados) aparecem na resposta.

## Payload
```
' OR 1=1--
```

URL completa com o payload:
```
https://lab-id.web-security-academy.net/filter?category=Gifts'+OR+1=1--
```

## Por que funciona
- A aspa simples (`'`) fecha a string da categoria no SQL.
- `OR 1=1` adiciona uma condição que é sempre verdadeira, fazendo a cláusula WHERE retornar todos os registros.
- O duplo traço (`--`) comenta o restante da query original, eliminando a condição `AND released = 1`.
- Query resultante: `SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1`
- O resultado: todos os produtos são retornados, independente do status `released`.
