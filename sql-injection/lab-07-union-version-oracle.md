# Lab 07 — SQL injection attack, querying the database type and version on Oracle

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle
**Categoria:** SQL Injection

## Objetivo
Exibir a string de versão do banco de dados Oracle usando um UNION attack.

## Vulnerabilidade
O parâmetro `category` é vulnerável a SQL injection em um banco Oracle. A view `v$version` contém informações de versão do banco e pode ser consultada via UNION. Em Oracle, todo `SELECT` deve incluir uma cláusula `FROM` — a tabela built-in `dual` é usada quando não se precisa de dados reais.

## Passos para resolver
1. Confirme o número de colunas usando a tabela `dual` do Oracle:
   ```sql
   ' UNION SELECT NULL,NULL FROM dual--
   ```
2. Confirme quais colunas aceitam texto:
   ```sql
   ' UNION SELECT 'a','a' FROM dual--
   ```
3. Execute a query de versão usando `v$version`:

## Payload
```sql
' UNION SELECT banner,NULL FROM v$version--
```

Alternativa (retorna apenas o número de versão):
```sql
' UNION SELECT version,NULL FROM v$instance--
```

URL com payload:
```
/filter?category=Gifts'+UNION+SELECT+banner,NULL+FROM+v$version--
```

## Por que funciona
- A view `v$version` no Oracle contém múltiplas linhas com informações do banco e dos componentes.
- A coluna `banner` contém a descrição completa de cada componente, algo como: `Oracle Database 11g Express Edition Release 11.2.0.2.0 - 64bit Production`.
- A particularidade do Oracle de exigir `FROM` torna o uso de `FROM dual` obrigatório em queries sem tabela real.
- Identificar o tipo de banco é o primeiro passo em qualquer engajamento real, pois determina quais payloads funcionarão nas etapas seguintes.
