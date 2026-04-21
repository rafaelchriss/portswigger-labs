# Lab 02 — Manipulando o Handshake WebSocket para Explorar Vulnerabilidades

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities
**Categoria:** WebSockets

## Objetivo

Bypassar filtro XSS baseado em IP usando header `X-Forwarded-For` no handshake e ofuscação de payload.

## Vulnerabilidade

A aplicação tem:
- Filtro XSS agressivo que detecta e bloqueia payloads comuns (case-sensitive)
- Sistema de banimento de IP após detecção de XSS
- Validação no lado do servidor via IP

**Técnicas de bypass:**
1. **Bypass de IP ban:** Adicionar `X-Forwarded-For: IP_DIFERENTE` ao handshake WebSocket para spoof do IP
2. **Bypass de filtro:** Ofuscar payload com variação de capitalização (filtro é case-sensitive)

## Passos para resolver

1. Enviar payload normal `<img src=1 onerror=alert(1)>` → confirmar bloqueio e banimento de IP
2. Ativar Intercept no Burp Proxy
3. Recarregar o chat (novo handshake WebSocket)
4. Interceptar o handshake e adicionar o header: `X-Forwarded-For: 1.1.1.1`
5. Encaminhar o handshake modificado
6. Enviar payload ofuscado com capitalização mista

## Exploit / Payload

**Passo 1 — Payload normal (será bloqueado e bane o IP):**
```json
{"message":"<img src=1 onerror=alert(1)>"}
```

**Passo 2 — Adicionar ao handshake WebSocket (no Burp Intercept):**
```http
GET /chat HTTP/1.1
Host: SEU-LAB-ID.web-security-academy.net
Upgrade: websocket
Connection: Upgrade
X-Forwarded-For: 1.2.3.4
Sec-WebSocket-Key: ...
```

**Passo 3 — Payload ofuscado (bypass de filtro case-sensitive):**
```json
{"message":"<img src=1 oNeRrOr=alert`1`>"}
```

**Variações de ofuscação:**
```html
<img SrC=1 OnErRoR=alert(1)>
<IMG SRC=x onERROR=alert(1)>
<iMg src=1 onerror=alert`1`>
```

## Por que funciona

O sistema de banimento de IP usa o IP da requisição para decidir se bloqueia um usuário. O header `X-Forwarded-For` é um header HTTP padrão adicionado por proxies para indicar o IP original do cliente. Se o servidor confia nesse header sem validação, o atacante pode spoof o IP simplesmente modificando o valor no handshake WebSocket — cada novo handshake com um `X-Forwarded-For` diferente representa um "novo IP" para o servidor. O filtro XSS é case-sensitive, bloqueando strings como `onerror` em minúsculo, mas `oNeRrOr` contém os mesmos caracteres em ordem diferente e passa pelo filtro enquanto é interpretado identicamente pelo navegador — HTML é case-insensitive para atributos de evento.
