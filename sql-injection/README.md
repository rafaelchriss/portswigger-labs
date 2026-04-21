# SQL Injection — PortSwigger Labs

Índice de todos os labs de SQL Injection da PortSwigger Web Security Academy.  
Baseado no conteúdo de `/home/rafael/sec_sqli.md`.

---

## Índice de Labs

| # | Nome | Nível | Arquivo |
|---|------|-------|---------|
| 01 | SQL injection vulnerability in WHERE clause allowing retrieval of hidden data | Apprentice | [lab-01-where-clause-bypass.md](lab-01-where-clause-bypass.md) |
| 02 | SQL injection vulnerability allowing login bypass | Apprentice | [lab-02-login-bypass.md](lab-02-login-bypass.md) |
| 03 | SQL injection UNION attack, determining the number of columns returned by the query | Practitioner | [lab-03-union-number-of-columns.md](lab-03-union-number-of-columns.md) |
| 04 | SQL injection UNION attack, finding a column containing text | Practitioner | [lab-04-union-find-text-column.md](lab-04-union-find-text-column.md) |
| 05 | SQL injection UNION attack, retrieving data from other tables | Practitioner | [lab-05-union-retrieve-data-other-tables.md](lab-05-union-retrieve-data-other-tables.md) |
| 06 | SQL injection UNION attack, retrieving multiple values in a single column | Practitioner | [lab-06-union-multiple-values-single-column.md](lab-06-union-multiple-values-single-column.md) |
| 07 | SQL injection attack, querying the database type and version on Oracle | Practitioner | [lab-07-union-version-oracle.md](lab-07-union-version-oracle.md) |
| 08 | SQL injection attack, querying the database type and version on MySQL and Microsoft | Practitioner | [lab-08-union-version-mysql-microsoft.md](lab-08-union-version-mysql-microsoft.md) |
| 09 | SQL injection attack, listing the database contents on non-Oracle databases | Practitioner | [lab-09-list-contents-non-oracle.md](lab-09-list-contents-non-oracle.md) |
| 10 | SQL injection attack, listing the database contents on Oracle | Practitioner | [lab-10-list-contents-oracle.md](lab-10-list-contents-oracle.md) |
| 11 | Blind SQL injection with conditional responses | Practitioner | [lab-11-blind-conditional-responses.md](lab-11-blind-conditional-responses.md) |
| 12 | Blind SQL injection with conditional errors | Practitioner | [lab-12-blind-conditional-errors.md](lab-12-blind-conditional-errors.md) |
| 13 | Visible error-based SQL injection | Practitioner | [lab-13-visible-error-based.md](lab-13-visible-error-based.md) |
| 14 | Blind SQL injection with time delays | Practitioner | [lab-14-blind-time-delays.md](lab-14-blind-time-delays.md) |
| 15 | Blind SQL injection with time delays and information retrieval | Practitioner | [lab-15-blind-time-delays-retrieval.md](lab-15-blind-time-delays-retrieval.md) |
| 16 | Blind SQL injection with out-of-band interaction | Expert | [lab-16-blind-out-of-band.md](lab-16-blind-out-of-band.md) |
| 17 | SQL injection with filter bypass via XML encoding | Practitioner | [lab-17-filter-bypass-xml-encoding.md](lab-17-filter-bypass-xml-encoding.md) |

---

## Distribuição por Nível

| Nível | Quantidade |
|-------|-----------|
| Apprentice | 2 (labs 01–02) |
| Practitioner | 14 (labs 03–15, 17) |
| Expert | 1 (lab 16) |

---

## Técnicas Cobertas

- **In-band SQLi:** Labs 01–10 — extração direta de dados via resposta HTTP
- **UNION attacks:** Labs 03–10 — recuperação de dados de outras tabelas
- **Blind SQLi (conditional responses):** Lab 11 — oráculo via conteúdo da página
- **Blind SQLi (conditional errors):** Lab 12 — oráculo via código de status HTTP
- **Error-based SQLi:** Lab 13 — exfiltração via mensagens de erro detalhadas
- **Time-based blind SQLi:** Labs 14–15 — oráculo via tempo de resposta
- **Out-of-band (OAST):** Lab 16 — exfiltração via DNS/HTTP para servidor externo
- **WAF bypass:** Lab 17 — contorno de filtros via codificação XML

---

*Todos os labs baseados nos materiais públicos da PortSwigger Web Security Academy.*  
*Referência principal: https://portswigger.net/web-security/sql-injection*
