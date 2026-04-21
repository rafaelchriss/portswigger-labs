# Lab 01 — Manipulando Mensagens WebSocket para Explorar Vulnerabilidades

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities
**Categoria:** WebSockets

## Objetivo

Injetar XSS via mensagem WebSocket para executar `alert(1)` no navegador do agente de suporte.

## Vulnerabilidade

A aplicação de chat ao vivo transmite mensagens via WebSocket. O servidor renderiza as mensagens no navegador do agente de suporte sem sanitização — XSS refletido via WebSocket. Não há validação ou encoding das mensagens recebidas antes de serem exibidas no DOM.

**Fluxo de ataque:**
```
Vítima/atacante envia mensagem WebSocket com payload XSS
→ Servidor retransmite mensagem para o agente de suporte
→ Agente vê a mensagem renderizada sem sanitização
→ XSS executa no navegador do agente
```

## Passos para resolver

1. Abrir o chat ao vivo → enviar mensagem normal para capturar no Burp
2. No Burp Proxy → WebSockets history → localizar a mensagem enviada
3. Com botão direito → "Send to Repeater"
4. No Repeater, modificar o corpo da mensagem para o payload XSS
5. Enviar a mensagem modificada — `alert(1)` executa no navegador do agente

## Exploit / Payload

**Payload principal via Burp Repeater:**

```json
{"message":"<img src=1 onerror='alert(1)'>"}
```

**Payload alternativo (sem aspas simples — bypass de filtros básicos):**

```json
{"message":"<img src=x onerror=alert`1`>"}
```

**Variações para bypass:**
```html
<img SrC=1 OnErRoR=alert(1)>
<IMG SRC=x onERROR=alert(1)>
<iMg src=1 onerror=alert`1`>
```

## Por que funciona

O protocolo WebSocket transmite mensagens como dados brutos sem encoding automático. Quando o servidor recebe uma mensagem de um usuário e a retransmite para outros participantes (neste caso, o agente de suporte), o cliente do agente recebe o HTML/JavaScript bruto e o insere no DOM via `innerHTML` ou método equivalente sem sanitização. A tag `<img>` com `src=1` (inválido) dispara o evento `onerror`, que executa o JavaScript. O protocolo WebSocket em si não oferece proteção contra injeção de conteúdo — a segurança depende inteiramente da sanitização feita pela aplicação.
