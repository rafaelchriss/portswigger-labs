# Lab 08 — SameSite Strict Bypass via Client-Side Redirect

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-client-side-redirect
**Categoria:** CSRF

## Objetivo

Contornar SameSite=Strict explorando um gadget de redirecionamento JavaScript no mesmo site.

## Vulnerabilidade

O formulário de e-mail não usa tokens CSRF, mas os cookies são SameSite=Strict — bloqueando qualquer requisição cross-site. No entanto, a página `/post/comment/confirmation` usa JavaScript para redirecionar com base no parâmetro `postId`, e esse parâmetro é vulnerável a path traversal.

**Por que funciona:**
- SameSite=Strict bloquearia uma requisição direta do exploit server
- Mas o exploit aponta para o próprio domínio alvo (`/post/comment/confirmation`)
- Essa requisição inicial é same-site → cookies incluídos
- O JavaScript do servidor redireciona para o endpoint de mudança de e-mail
- O redirecionamento client-side **não é** cross-site → cookies continuam incluídos
- A mudança de e-mail é executada com a sessão da vítima

## Passos para resolver

1. Explorar a página de confirmação de comentário no Burp — identificar redirecionamento JavaScript
2. Testar path traversal: `?postId=1/../../my-account/change-email?email=teste@teste.com&submit=1`
3. Confirmar que o e-mail foi alterado (o cookie SameSite=Strict foi incluído pois é same-site)
4. Montar exploit com `document.location` e entregar à vítima

## Exploit / Payload

```html
<html>
  <body>
    <script>
      /*
       * Visitamos uma página do PRÓPRIO site alvo.
       * O parâmetro postId é injetável com path traversal.
       * O JS da página redireciona para /my-account/change-email
       * Todos os cookies SameSite=Strict são incluídos pois é same-site.
       * %26 = & (codificado para manter dentro do parâmetro postId)
       */
      document.location = "https://SEU-LAB-ID.web-security-academy.net/post/comment/confirmation?postId=1/../../my-account/change-email?email=pwned%40attacker.com%26submit=1";
    </script>
  </body>
</html>
```

## Por que funciona

SameSite=Strict impede que cookies sejam enviados em qualquer requisição originada de um domínio diferente, independente do método HTTP. A técnica de bypass explora o fato de que um "gadget" de redirecionamento no próprio site alvo pode ser usado como trampolim. O exploit envia a vítima para uma página legítima do site alvo (first hop), que por ser same-site recebe os cookies Strict. Essa página contém JavaScript que redireciona para o endpoint sensível usando o parâmetro `postId` vulnerável a path traversal. Como esse segundo redirecionamento ocorre inteiramente dentro do mesmo site (client-side), o navegador mantém os cookies Strict na requisição resultante, executando a ação como se fosse legítima.
