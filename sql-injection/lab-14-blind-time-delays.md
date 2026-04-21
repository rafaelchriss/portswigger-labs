# Lab 14 — Blind SQL injection with time delays

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/sql-injection/blind/lab-time-delays
**Categoria:** SQL Injection

## Objetivo
Provar a existência de SQL injection em um banco de dados que não retorna resultados nem erros visíveis, usando um delay de 10 segundos como prova de exploração.

## Vulnerabilidade
A aplicação não muda em nada sua resposta (nem conteúdo nem status HTTP) com base na query. A única forma de detectar SQLi é através de atrasos no tempo de resposta. O banco usado neste lab é PostgreSQL. O cookie `TrackingId` é vulnerável.

## Passos para resolver
1. Intercepte a requisição contendo o cookie `TrackingId`.
2. Envie para o Burp Repeater.
3. Modifique o `TrackingId` com o payload de time delay abaixo.
4. Envie a requisição e observe que a resposta demora aproximadamente 10 segundos.
5. O lab está resolvido quando a aplicação responder com o delay.

## Payload
```
TrackingId=x'||pg_sleep(10)--
```

Payloads por banco de dados:
```sql
-- Oracle
TrackingId=x'||dbms_pipe.receive_message(('a'),10)--

-- Microsoft SQL Server
TrackingId=x'; WAITFOR DELAY '0:0:10'--

-- PostgreSQL
TrackingId=x'||pg_sleep(10)--

-- MySQL
TrackingId=x'||SLEEP(10)--
```

## Por que funciona
- Time-based blind SQLi é a técnica mais lenta porém mais universalmente aplicável.
- Funciona mesmo quando não há diferença visível alguma na resposta (nem conteúdo, nem status HTTP, nem cookies).
- O delay é a única forma de confirmar execução da query.
- Em PostgreSQL, `||` é o operador de concatenação. Ao usar `x'||pg_sleep(10)--`, a query executa a função `pg_sleep(10)` como parte de uma concatenação de string — mesmo sem retornar valor útil, a função é executada e o servidor aguarda 10 segundos.
- Em ambientes reais, o atacante testa cada banco com seu payload específico até encontrar qual atrasa a resposta.
- Para extração de dados, o delay é combinado com condições CASE WHEN (ver Lab 15).
