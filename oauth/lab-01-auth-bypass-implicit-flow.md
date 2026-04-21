# Lab 01 — Authentication Bypass via OAuth Implicit Flow

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/oauth/lab-oauth-authentication-bypass-via-oauth-implicit-flow
**Categoria:** OAuth

## Objetivo
Logar como Carlos manipulando os dados enviados no fluxo OAuth implícito.

## Vulnerabilidade
A aplicação cliente não valida se o access token pertence ao usuário cujos dados foram submetidos no `POST /authenticate`. O servidor confia nos dados do usuário enviados pela aplicação cliente sem correlacionar com o token recebido — qualquer combinação de email + token é aceita, mesmo que o token pertença a outro usuário.

## Credenciais
- Conta própria: `wiener:peter`
- Vítima: `carlos@carlos-montoya.net`

## Passos para resolver
1. Completar o login OAuth normalmente com `wiener:peter`
2. Examinar o histórico do proxy — localizar `GET /auth?client_id=...` para entender o fluxo
3. Identificar a requisição `POST /authenticate` onde a aplicação envia dados do usuário ao servidor
4. Interceptar o `POST /authenticate` (ou enviá-lo ao Repeater) e alterar o campo email:
   ```
   email=carlos@carlos-montoya.net
   ```
5. Usar "Request in browser" para definir o cookie de sessão e acessar como Carlos

## Payload / Exploit
```http
POST /authenticate HTTP/1.1

email=carlos@carlos-montoya.net&username=carlos&token=TOKEN_DE_WIENER
```

## Por que funciona
No fluxo OAuth implícito, o access token é entregue diretamente ao front-end via fragmento de URL. A aplicação cliente então envia os dados do usuário (obtidos do provedor OAuth) junto com o token ao seu próprio servidor para criar/estabelecer a sessão. Se o servidor não verifica que o token pertence ao usuário reivindicado — apenas que o token é válido — um atacante pode substituir o email no POST para se passar por qualquer usuário. O servidor autentica Carlos porque recebe o email dele, sem verificar que o token pertence a wiener.
