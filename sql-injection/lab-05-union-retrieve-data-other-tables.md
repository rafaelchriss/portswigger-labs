# Lab 05 — SQL injection UNION attack, retrieving data from other tables

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables
**Categoria:** SQL Injection

## Objetivo
Usar um UNION attack para recuperar todos os usernames e senhas da tabela `users`, depois fazer login como `administrator`.

## Vulnerabilidade
O parâmetro `category` é vulnerável a SQL injection. O banco de dados contém uma tabela chamada `users` com colunas `username` e `password`. A query original retorna 2 colunas, ambas compatíveis com texto (string), permitindo extração direta de credenciais via UNION.

## Passos para resolver
1. Confirme o número de colunas (são 2):
   ```sql
   ' UNION SELECT NULL,NULL--
   ```
2. Confirme que ambas as colunas aceitam texto:
   ```sql
   ' UNION SELECT 'abc','def'--
   ```
   Se a resposta contiver `abc` e `def`, ambas são colunas de texto.
3. Execute o UNION para recuperar as credenciais com o payload principal abaixo.
4. A resposta da aplicação exibirá os usernames e senhas da tabela `users`.
5. Localize a linha com `administrator` e copie a senha.
6. Acesse `/login` e faça login com `administrator` e a senha obtida.

## Payload
```sql
' UNION SELECT username,password FROM users--
```

URL completa:
```
/filter?category=Gifts'+UNION+SELECT+username,password+FROM+users--
```

## Por que funciona
- Este é o ataque UNION clássico para exfiltração de credenciais.
- Como a query original retorna 2 colunas de texto, o UNION com `username, password FROM users` é direto — os tipos de dados são compatíveis.
- O resultado da query injetada é adicionado às linhas retornadas pela query original e exibido na página.
- Em cenários reais, o nome das tabelas e colunas deve ser descoberto primeiro via `information_schema` (labs 9 e 10). O lab assume que você já conhece os nomes `users`, `username` e `password` para simplificar o exercício.
