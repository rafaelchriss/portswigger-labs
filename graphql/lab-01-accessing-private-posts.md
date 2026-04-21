# Lab 01 — Accessing Private GraphQL Posts

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts  
**Categoria:** GraphQL

## Objetivo
Encontrar e ler um post de blog oculto que contém uma senha, explorando um campo não exibido na interface (`postPassword`) exposto pelo schema GraphQL.

## Vulnerabilidade
A API GraphQL expõe o campo `postPassword` no tipo `BlogPost`, mas a interface web não o renderiza. Posts com IDs não exibidos (ex: ID 3) existem no banco mas são ocultados da listagem. Via introspection, é possível descobrir todos os campos disponíveis e consultá-los diretamente, bypassando os controles de visibilidade da interface.

## Passos para resolver
1. Acesse a página do blog e observe no histórico do Burp Proxy as requisições GraphQL.
2. Identifique que posts são numerados sequencialmente mas o ID 3 está faltando — post oculto.
3. Localize uma requisição `POST /graphql/v1` no Proxy. Envie para o Repeater.
4. Clique com botão direito no painel Request > **GraphQL > Set introspection query**. Envie.
5. Clique com botão direito na resposta > **GraphQL > Save GraphQL queries to site map**.
6. Vá para **Target > Site map** e revise as queries disponíveis.
7. Identifique que o tipo `BlogPost` expõe o campo `postPassword`.
8. No Repeater, modifique a query para incluir `postPassword` e consulte o ID 3.
9. O campo retorna a senha — clique em "Submit solution" e insira a senha.

## Payload / Script

**Query para acessar o post oculto:**
```graphql
query getBlogPost($id: Int!) {
  getBlogPost(id: $id) {
    id
    title
    author
    summary
    paragraphs
    postPassword
  }
}
```

**Variáveis:**
```json
{ "id": 3 }
```

**Query de introspection para descobrir campos:**
```graphql
{ __schema { queryType { name } types { name fields { name type { name } } } } }
```

## Por que funciona
GraphQL usa um único endpoint para todas as operações. A interface web envia queries que não incluem `postPassword`, mas o campo existe no schema e não possui controle de acesso no nível do resolvedor — apenas é omitido da UI. Como introspection está habilitada, qualquer cliente pode descobrir todos os campos disponíveis. Qualquer cliente com acesso ao endpoint pode então solicitar esses campos diretamente, independente do que a interface web decide mostrar. O controle de acesso precisa ser implementado no resolvedor GraphQL, não apenas na UI.
