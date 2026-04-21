# Lab 19 — Reflected XSS with some SVG markup allowed

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed  
**Categoria:** XSS

## Objetivo
Executar `alert()` usando markup SVG quando a maioria das tags e event handlers estão bloqueados.

## Vulnerabilidade
O WAF bloqueia a maioria das tags HTML e event handlers comuns (`onclick`, `onerror`, `onload`), mas permite algumas tags relacionadas a SVG. Elementos SVG possuem seus próprios eventos de animação (como `onbegin`, `onend`) que podem não estar na lista de bloqueio do WAF.

## Passos para resolver

**Passo 1: Enumerar tags SVG permitidas com Burp Intruder**
- Teste: `<svg>`, `<animatetransform>`, `<animate>`, `<set>`, `<use>`, `<image>`
- **Resultado típico:** `<svg>` e `<animatetransform>` são permitidos

**Passo 2: Enumerar eventos SVG permitidos com Burp Intruder**
- Teste eventos específicos de SVG: `onbegin`, `onend`, `onrepeat`, `onload`, `onabort`
- **Resultado típico:** `onbegin` está disponível em `<animatetransform>`

**Passo 3: Construir e testar o payload final**

## Payload
```html
<svg><animatetransform onbegin=alert(1) attributeName=transform>
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search=<svg><animatetransform onbegin=alert(1) attributeName=transform>
```

## Por que funciona
- `<svg>` cria o container SVG, que é permitido pelo WAF
- `<animatetransform>` é um elemento de animação SVG, também permitido
- O atributo `onbegin` é um evento de animação SVG que dispara quando a animação começa — imediatamente ao renderizar o elemento
- `attributeName=transform` é necessário para que o elemento `<animatetransform>` seja sintaticamente válido
- O evento `onbegin` não está na lista de bloqueio do WAF (que bloqueia apenas handlers HTML comuns)
