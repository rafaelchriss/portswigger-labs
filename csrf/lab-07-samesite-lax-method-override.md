# Lab 07 — SameSite Lax Bypass via Method Override

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-lax-bypass-via-method-override
**Categoria:** CSRF

## Objetivo

Contornar SameSite Lax usando override de método HTTP via parâmetro `_method`.

## Vulnerabilidade

O endpoint de mudança de e-mail não tem tokens CSRF e usa SameSite=Lax (padrão do Chrome). O SameSite Lax permite cookies em GETs de navegação top-level. O framework aceita um parâmetro `_method=POST` em requisições GET para simular POST no backend, permitindo enviar dados de forma cross-site.

**Por que funciona:**
- SameSite Lax permite cookies em `GET` top-level navigation
- `document.location = 'https://alvo.com/...'` conta como navegação top-level
- O backend interpreta `_method=POST` como um POST real
- Resultado: cookies incluídos + ação POST executada

## Passos para resolver

1. Confirmar ausência de tokens na requisição de mudança de e-mail
2. No Burp Repeater, testar GET com `?email=teste@teste.com&_method=POST`
3. Verificar que o e-mail foi alterado (resposta 302)
4. Montar exploit com `document.location` e entregar à vítima

## Exploit / Payload

```html
<html>
  <body>
    <script>
      // Navegação top-level: cookies SameSite=Lax são incluídos
      // _method=POST engana o backend
      document.location = "https://SEU-LAB-ID.web-security-academy.net/my-account/change-email?email=pwned%40attacker.com&_method=POST";
    </script>
  </body>
</html>
```

## Por que funciona

O atributo SameSite=Lax bloqueia cookies em requisições cross-site exceto em navegações top-level via método GET. Frameworks como Ruby on Rails e alguns outros implementam "method override" — aceitam um parâmetro `_method` para simular métodos HTTP que formulários HTML não suportam nativamente. Ao usar `document.location` para redirecionar o navegador da vítima, o atacante provoca uma navegação top-level GET que inclui os cookies Lax, mas o backend processa como se fosse um POST graças ao parâmetro `_method=POST`. O resultado é a execução da ação sensível com os cookies legítimos da vítima.
