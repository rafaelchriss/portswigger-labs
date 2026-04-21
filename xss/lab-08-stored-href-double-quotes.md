# Lab 08 — Stored XSS into anchor href attribute with double quotes HTML-encoded

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/cross-site-scripting/stored/lab-href-attribute-double-quotes-html-encoded  
**Categoria:** XSS

## Objetivo
Submeter um comentário que execute `alert()` quando o nome do autor é clicado.

## Vulnerabilidade
O campo "Website" do formulário de comentários é inserido no atributo `href` de um link que exibe o nome do autor. As aspas duplas são codificadas (impedindo quebra do atributo), mas o protocolo `javascript:` não é filtrado, permitindo injetar uma URL JavaScript executável.

```html
<a href="[CAMPO WEBSITE]">Nome do Autor</a>
```

## Passos para resolver
1. Acesse qualquer post do blog
2. Vá à seção de comentários
3. Preencha os campos:
   - **Name:** qualquer nome
   - **Email:** email válido
   - **Website:** o payload (campo que vai para o `href`)
   - **Comment:** qualquer texto
4. Submeta o comentário
5. Visualize o post — clique no nome do autor para disparar o alert

## Payload
```
javascript:alert(1)
```

## Por que funciona
O valor do campo "Website" é armazenado e depois inserido diretamente no `href` do link do autor:
```html
<a href="javascript:alert(1)">Nome do Autor</a>
```
Quando o usuário clica no link, o navegador interpreta o `href` como código JavaScript e o executa. Mesmo que `"` esteja codificado (impedindo escapar do atributo), o protocolo `javascript:` funciona dentro do valor do `href` sem precisar sair do atributo.
