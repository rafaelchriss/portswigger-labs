# WebSockets

Exploits e soluções dos labs de WebSockets da PortSwigger Web Security Academy.

> Referência: https://portswigger.net/web-security/websockets

---

## Índice de Labs

| # | Arquivo | Nome | Nível |
|---|---------|------|-------|
| 01 | [lab-01-manipulating-messages-xss.md](lab-01-manipulating-messages-xss.md) | Manipulando Mensagens WebSocket para Explorar Vulnerabilidades | Apprentice |
| 02 | [lab-02-manipulating-handshake-bypass-ip.md](lab-02-manipulating-handshake-bypass-ip.md) | Manipulando o Handshake WebSocket para Explorar Vulnerabilidades | Practitioner |
| 03 | [lab-03-cross-site-websocket-hijacking.md](lab-03-cross-site-websocket-hijacking.md) | Cross-Site WebSocket Hijacking (CSWSH) | Practitioner |

---

## Resumo das Técnicas

| Técnica | Labs |
|---------|------|
| XSS via mensagem WebSocket sem sanitização | 01 |
| Bypass de IP ban via `X-Forwarded-For` + ofuscação de payload | 02 |
| CSWSH — sequestro de sessão WebSocket sem token CSRF | 03 |

---

## Estrutura do Handshake WebSocket

```http
# Upgrade HTTP → WebSocket:
GET /chat HTTP/1.1
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: [base64 aleatório]
Sec-WebSocket-Version: 13
Origin: https://alvo.com
Cookie: session=VALOR_SESSAO

# Resposta de aceite:
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
```

## Verificar Vulnerabilidade CSWSH (Burp Repeater)

Modificar `Origin` no handshake para origem externa. Se responder com `101` → vulnerável.
