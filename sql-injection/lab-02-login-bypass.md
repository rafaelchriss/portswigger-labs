# Lab 02 — SQL injection vulnerability allowing login bypass

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/sql-injection/lab-login-bypass
**Categoria:** SQL Injection

## Objetivo
Explorar uma vulnerabilidade de SQL injection no formulário de login para autenticar como o usuário `administrator` sem conhecer a senha.

## Vulnerabilidade
O campo `username` do formulário de login é inserido diretamente na query SQL sem sanitização. A verificação de senha pode ser completamente eliminada por injeção de comentário SQL.

A query original:
```sql
SELECT * FROM users WHERE username = 'admin' AND password = 'senha_aqui'
```

## Passos para resolver
1. Acesse a página de login da aplicação (`/login`).
2. No campo **username**, insira o payload abaixo.
3. No campo **password**, insira qualquer valor (pode ser deixado em branco ou com texto qualquer).
4. Clique em "Log in".
5. A aplicação redirecionará para a área autenticada como `administrator`.

## Payload
```sql
administrator'--
```

(inserir no campo username; qualquer valor no campo password)

## Por que funciona
- Ao inserir `administrator'--` no campo username, a query é modificada.
- A aspa simples fecha a string do username.
- O duplo traço (`--`) comenta todo o restante da query, incluindo `AND password = '...'`.
- Query resultante: `SELECT * FROM users WHERE username = 'administrator'--' AND password = ''`
- O banco de dados autentica o usuário `administrator` sem verificar a senha.
- A resposta será um redirecionamento HTTP 302, indicando login bem-sucedido.

Variação alternativa (campo password):
```sql
' OR 1=1--
```
Com `administrator` no campo username e esse payload no campo password, a query resultante também autentica.
