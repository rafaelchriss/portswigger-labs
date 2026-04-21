# Lab 26 — Reflected XSS in a JavaScript URL with some characters blocked

**Nível:** Expert  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-url-some-characters-blocked  
**Categoria:** XSS

## Objetivo
Executar `alert(1337)` saindo de uma URL JavaScript onde alguns caracteres são bloqueados.

## Vulnerabilidade
O input é inserido dentro de uma URL `javascript:` em um atributo `href`. Alguns caracteres estão bloqueados (incluindo espaços e possivelmente parênteses). É possível chamar funções sem parênteses usando o mecanismo de tratamento de exceções do JavaScript: `throw` com `onerror`.

## Passos para resolver
1. Identifique o link onde o input é refletido como URL `javascript:`
2. Confirme que espaços estão bloqueados (use `/**/` como substituto)
3. Use `throw` combinado com `onerror` para chamar `alert` sem parênteses com argumento
4. Acesse a URL com o payload no parâmetro `returnPath`

## Payload
```
javascript:throw/**/onerror=alert,1337
```

**Variante com bloco:**
```
javascript:{throw/**/onerror=alert,1337}//
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/post/comment/confirmation?postId=1&returnPath=javascript:{throw/**/onerror=alert,1337}
```

## Por que funciona
JavaScript permite chamar funções sem parênteses usando exceções:
- `onerror=alert` define o handler de erro global como a função `alert`
- `throw 1337` lança uma exceção com o valor `1337`
- O handler `onerror` captura a exceção e chama `alert(1337)`
- O comentário `/**/` substitui o espaço bloqueado entre `throw` e `onerror`
- O operador vírgula `,` separa as duas expressões dentro do `throw`
- `{...}` agrupa as expressões em um bloco, e `//` comenta qualquer código restante

O resultado é `alert(1337)` executado sem usar parênteses após `alert` e sem espaços literais.
