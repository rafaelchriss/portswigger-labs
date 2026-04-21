# Lab 17 — Reflected XSS into HTML context with most tags and attributes blocked

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked  
**Categoria:** XSS

## Objetivo
Executar `print()` via XSS contornando um WAF que bloqueia a maioria das tags e atributos HTML.

## Vulnerabilidade
Existe XSS refletido na busca, mas um WAF bloqueia tags e atributos comuns (`<script>`, `<img>`, `onclick`, `onerror`, etc.). É necessário enumerar quais tags e event handlers são permitidos, depois construir um payload que combine os elementos disponíveis para executar código.

## Passos para resolver

**Passo 1: Enumerar tags permitidas com Burp Intruder**
1. Intercepte a requisição de busca no Burp
2. Envie para o Intruder e defina o payload position: `search=<§tag§>`
3. Use o XSS cheat sheet da PortSwigger como lista de payloads (Export para Burp)
4. Execute o ataque — tags bloqueadas retornam 400; as permitidas retornam 200
5. **Resultado típico:** a tag `<body>` está permitida

**Passo 2: Enumerar event handlers permitidos com Burp Intruder**
1. Configure o Intruder: `search=<body §event§=1>`
2. Use a lista de event handlers do cheat sheet como payloads
3. **Resultado típico:** `onresize` está disponível

**Passo 3: Montar o exploit**
Como `onresize` é acionado quando a janela é redimensionada, o exploit usa um iframe que se redimensiona automaticamente após carregar:

## Payload
```html
<iframe src="https://[LAB-ID].web-security-academy.net/?search=<body onresize=print()>" onload=this.style.width='100px'>
```

(Cole no corpo do exploit server e entregue à vítima)

## Por que funciona
- A tag `<body>` e o evento `onresize` passam pelo WAF (não estão na lista de bloqueio)
- O iframe carrega a página vulnerável com o `<body onresize=print()>` inserido
- O evento `onload` do iframe altera a largura do iframe para `100px`
- Isso redimensiona o conteúdo dentro do iframe, disparando `onresize` no `<body>` da página interna
- `print()` é executado sem necessidade de interação do usuário
