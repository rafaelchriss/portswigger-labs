# Lab 02 — Forced OAuth Profile Linking

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/oauth/lab-oauth-forced-oauth-profile-linking
**Categoria:** OAuth

## Objetivo
Usar CSRF para vincular seu perfil de rede social à conta do administrador, efetuar login como admin e deletar Carlos.

## Vulnerabilidade
O fluxo de vinculação OAuth não usa o parâmetro `state` (proteção anti-CSRF). Sem o `state`, um atacante pode forçar o navegador da vítima a completar o fluxo de vinculação usando um código de autorização obtido pelo atacante, vinculando o perfil social do atacante à conta da vítima.

## Credenciais
- Conta no blog: credenciais fornecidas pelo lab
- Conta na rede social: credenciais fornecidas pelo lab

## Passos para resolver
1. Fazer login no blog e na rede social com as credenciais fornecidas
2. Iniciar a vinculação de perfil social — capturar `GET /auth?client_id=...` no Burp
3. Antes do callback ser processado, interceptar `GET /oauth-linking?code=AUTH_CODE` e **dropar** a requisição para que o código não seja consumido
4. Guardar a URL com o código de autorização (o código ainda é válido)
5. Criar exploit no exploit server:
   ```html
   <iframe src="https://LAB-ID.web-security-academy.net/oauth-linking?code=STOLEN_CODE"></iframe>
   ```
6. Entregar o exploit ao admin — o iframe força o navegador do admin a completar a vinculação, ligando o perfil do atacante à conta do admin
7. Fazer login no blog usando "Login with social network" — agora tem acesso como administrador
8. Acessar `/admin` e deletar Carlos

## Payload / Exploit
```html
<!-- Exploit entregue ao admin via exploit server -->
<iframe src="https://LAB-ID.web-security-academy.net/oauth-linking?code=STOLEN_CODE"></iframe>
```

## Por que funciona
Sem o parâmetro `state`, o endpoint `/oauth-linking` não pode verificar se a requisição originou de uma sessão legítima do usuário que deveria vincular a conta. O código de autorização obtido pelo atacante é válido e utilizável por qualquer sessão autenticada. Quando o admin (autenticado) carrega o iframe, seu navegador faz a requisição com a sessão do admin e o código do atacante — o servidor vincula o perfil social do atacante à conta do admin. O atacante então usa esse perfil social para logar como admin.
