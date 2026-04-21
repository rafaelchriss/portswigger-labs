# Lab 01 — Reflected XSS into HTML context with nothing encoded

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded  
**Categoria:** XSS

## Objetivo
Executar `alert()` via XSS refletido na funcionalidade de busca do blog.

## Vulnerabilidade
O input do usuário é refletido diretamente no corpo HTML da página sem nenhum tipo de codificação ou sanitização. O parâmetro `search` da URL é inserido literalmente entre tags `<p>`, permitindo injeção de qualquer markup HTML incluindo `<script>`.

## Passos para resolver
1. Acesse o blog e localize a barra de busca
2. Digite qualquer texto e observe que ele aparece diretamente na resposta HTML
3. Na URL, substitua o valor do parâmetro `search` pelo payload
4. Submeta a requisição

## Payload
```
<script>alert(1)</script>
```

## Por que funciona
A aplicação retorna o input diretamente na resposta:
```html
<p>Você pesquisou por: <script>alert(1)</script></p>
```
O navegador executa o bloco `<script>` e o `alert(1)` é disparado. Nenhuma codificação ou filtragem é aplicada, tornando trivial a injeção de qualquer tag HTML ou script.
