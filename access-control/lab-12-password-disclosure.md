# Lab 12 — User ID Controlled by Request Parameter with Password Disclosure

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure  
**Categoria:** Access Control

## Objetivo
Acessar o perfil do `administrator` via IDOR, extrair a senha do código-fonte e usá-la para fazer login e deletar `carlos`.

## Vulnerabilidade
A página de perfil do usuário exibe a senha atual preenchida em um campo de senha (com `type="password"`). Ao acessar o perfil de outro usuário via IDOR, a senha é exposta no HTML — apenas mascarada visualmente, mas presente no código-fonte. Senhas nunca devem ser pré-preenchidas em campos de formulário HTML.

## Credenciais
- Usuário: `wiener:peter`

## Passos para resolver
1. Faça login como `wiener:peter`.
2. Acesse a página "My Account" e observe a URL: `GET /my-account?id=wiener`.
3. Modifique o parâmetro `id` para `administrator`.
4. A página da conta do `administrator` será exibida, com um campo de senha preenchido (visualmente mascarado com `***`).
5. Inspecione o código-fonte da página (Ctrl+U ou via Burp) e procure pelo campo de senha.
6. Copie o valor do atributo `value` — essa é a senha do administrador.
7. Faça logout e faça login como `administrator` com a senha encontrada.
8. Acesse o painel admin e delete `carlos`.

## Requisições HTTP chave
```http
GET /my-account?id=administrator HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[cookie-do-wiener]
```

Campo de senha no código-fonte da resposta:
```html
<input type="password" name="password" value="s3cur3p4ss!" />
```

## Por que funciona
Dois problemas combinados tornam este lab explorável:
1. **IDOR**: A aplicação não verifica se o `id` da query string corresponde ao usuário da sessão, permitindo acessar o perfil do administrador.
2. **Senha no HTML**: A aplicação pré-preenche o campo de senha com o valor atual da senha em texto claro no atributo `value`. Embora `type="password"` mascare visualmente o campo no navegador, o valor está presente no HTML bruto e pode ser lido no código-fonte, no Burp Suite ou em qualquer interceptador de tráfego.
