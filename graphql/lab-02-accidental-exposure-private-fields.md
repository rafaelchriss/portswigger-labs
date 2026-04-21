# Lab 02 — Accidental Exposure of Private GraphQL Fields

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/graphql/lab-graphql-accidental-exposure-of-private-graphql-fields  
**Categoria:** GraphQL

## Objetivo
Explorar campos privados expostos acidentalmente na API GraphQL para obter credenciais do administrador e deletar o usuário `carlos`.

## Vulnerabilidade
A query `getUser` no schema GraphQL retorna tanto `username` quanto `password` para qualquer ID de usuário. Este campo `password` foi adicionado ao tipo durante o desenvolvimento e nunca deveria ter sido exposto publicamente. Como introspection está habilitada, o campo é descoberto e pode ser consultado por qualquer atacante, resultando em exposição de credenciais de todos os usuários, incluindo administradores.

## Passos para resolver
1. Acesse "My account" e tente fazer login. Observe no histórico que o login é enviado como mutation GraphQL.
2. Envie a requisição de login para o Repeater.
3. Use introspection para mapear o schema:
   - Botão direito > **GraphQL > Set introspection query** > Envie.
4. Salve as queries no site map: botão direito na resposta > **GraphQL > Save GraphQL queries to site map**.
5. Em **Target > Site map**, localize a query `getUser` — note que retorna `username` **e `password`**.
6. Envie a query `getUser` para o Repeater testando o ID 1 (administrador).
7. Use as credenciais obtidas para fazer login como administrador.
8. Acesse o painel admin e delete o usuário `carlos`.

## Payload / Script

**Query para obter credenciais:**
```graphql
query getUser($id: Int!) {
  getUser(id: $id) {
    username
    password
  }
}
```

**Variáveis:**
```json
{ "id": 1 }
```

**Introspection para descobrir o campo `password`:**
```graphql
{
  __schema {
    types {
      name
      fields {
        name
        type { name }
      }
    }
  }
}
```

## Por que funciona
Em GraphQL, todos os campos definidos no schema são acessíveis por padrão a menos que o servidor implemente controles de acesso explícitos nos resolvedores. O campo `password` foi provavelmente adicionado ao tipo `User` para facilitar debugging interno, mas nunca removido do schema de produção. Como introspection está habilitada, qualquer cliente descobre a existência do campo. Como não há verificação de autorização no resolvedor `getUser`, qualquer usuário autenticado (ou às vezes até não autenticado) pode consultar a senha de qualquer outro usuário por ID.
