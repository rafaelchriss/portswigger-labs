# OAuth Labs — PortSwigger Web Security Academy

Referência de labs de OAuth 2.0 cobrindo fluxo implícito, CSRF por ausência de `state`, manipulação de `redirect_uri` e exfiltração de tokens via open redirect e postMessage.

| # | Arquivo | Nome do Lab | Nível | Técnica Principal |
|---|---------|-------------|-------|-------------------|
| 01 | [lab-01-auth-bypass-implicit-flow.md](lab-01-auth-bypass-implicit-flow.md) | Authentication Bypass via OAuth Implicit Flow | Apprentice | Token não correlacionado com dados do usuário no POST |
| 02 | [lab-02-forced-oauth-profile-linking.md](lab-02-forced-oauth-profile-linking.md) | Forced OAuth Profile Linking | Practitioner | CSRF por ausência do parâmetro `state` |
| 03 | [lab-03-account-hijacking-redirect-uri.md](lab-03-account-hijacking-redirect-uri.md) | OAuth Account Hijacking via redirect_uri | Practitioner | `redirect_uri` sem validação — roubo de código |
| 04 | [lab-04-stealing-tokens-open-redirect.md](lab-04-stealing-tokens-open-redirect.md) | Stealing OAuth Access Tokens via Open Redirect | Practitioner | Path traversal no `redirect_uri` + open redirect encadeados |
| 05 | [lab-05-stealing-tokens-proxy-page.md](lab-05-stealing-tokens-proxy-page.md) | Stealing OAuth Access Tokens via a Proxy Page | Expert | Path traversal + postMessage com origin wildcard |

## Conceitos-Chave
- **Implicit Flow**: token entregue diretamente no fragmento de URL (legado, menos seguro)
- **Authorization Code Flow**: código trocado server-to-server (mais seguro)
- **Parâmetro `state`**: token anti-CSRF vinculado à sessão — obrigatório
- **`redirect_uri`**: deve ter whitelist exata no servidor OAuth
- **postMessage com `*`**: qualquer origem pode receber a mensagem — evitar em dados sensíveis

## Ferramentas Usadas
- Burp Suite (Proxy, Repeater, Intercept)
- Exploit Server (iframe, JavaScript, access log)
- Navegador web

## Credenciais Recorrentes
- Conta própria: `wiener:peter`
- Vítima/alvo: conta do administrador
- Vítima a deletar: `carlos`
