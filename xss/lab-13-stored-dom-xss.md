# Lab 13 — Stored DOM XSS

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored  
**Categoria:** XSS

## Objetivo
Submeter um comentário que execute `alert()` quando o post for visualizado.

## Vulnerabilidade
O blog carrega comentários via uma requisição fetch/XHR que retorna JSON. O JavaScript cliente processa esse JSON e insere o corpo dos comentários no DOM via `innerHTML` de forma insegura. O servidor sanitiza caracteres como `<` e `>` isolados, mas não identifica a sequência `<>` como uma tag vazia perigosa.

```javascript
fetch('/post/comment?postId=' + postId)
  .then(r => r.json())
  .then(data => {
    data.comments.forEach(comment => {
      commentDiv.innerHTML = comment.body;
    });
  });
```

## Passos para resolver
1. Acesse um post do blog
2. Submeta um comentário com o payload XSS no campo "Comment"
3. O servidor codifica `<` e `>` isolados, mas `<>` vazio passa pela sanitização
4. O `innerHTML` renderiza a sequência completa, criando o elemento malicioso

## Payload
```
<><img src=1 onerror=alert(1)>
```

## Por que funciona
O servidor usa uma função de sanitização que trata `<>` vazio como inofensivo e não o codifica. O `<>` passa pela verificação de segurança pois não corresponde a nenhuma tag HTML válida. Quando o `innerHTML` recebe a string `<><img src=1 onerror=alert(1)>`, o navegador ignora o `<>` vazio inválido e processa o `<img>` normalmente. A imagem falha ao carregar, disparando `onerror=alert(1)`.
