# Lab 02 — Stored XSS into HTML context with nothing encoded

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded  
**Categoria:** XSS

## Objetivo
Submeter um comentário que chame `alert()` quando visualizado por qualquer usuário.

## Vulnerabilidade
A funcionalidade de comentários armazena o input no banco de dados e o exibe sem codificação na página do post. Qualquer usuário que visualizar o post terá o script armazenado executado em seu navegador, caracterizando XSS persistente.

## Passos para resolver
1. Acesse qualquer post do blog
2. Role até a seção de comentários
3. Preencha os campos obrigatórios:
   - **Name:** qualquer nome (ex: "Atacante")
   - **Email:** email válido (ex: atacante@test.com)
   - **Website:** qualquer URL (ex: http://test.com)
   - **Comment:** o payload XSS
4. Clique em "Post Comment"
5. Clique em "Back to blog" para retornar à listagem
6. Quando a página carregar, o alert será disparado automaticamente

## Payload
```
<script>alert(1)</script>
```

## Por que funciona
O payload é salvo no banco de dados sem sanitização. Quando qualquer usuário (incluindo administradores) visitar a página do post, o browser renderiza o comentário armazenado e executa o bloco `<script>`. Diferente do Reflected XSS, aqui não é necessário convencer a vítima a clicar em um link — qualquer visita à página já dispara o ataque.
