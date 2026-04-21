# CORS — Cross-Origin Resource Sharing

Exploits e soluções dos labs de CORS da PortSwigger Web Security Academy.

> Referência: https://portswigger.net/web-security/cors

---

## Índice de Labs

| # | Arquivo | Nome | Nível |
|---|---------|------|-------|
| 01 | [lab-01-basic-origin-reflection.md](lab-01-basic-origin-reflection.md) | CORS Vulnerability with Basic Origin Reflection | Apprentice |
| 02 | [lab-02-trusted-null-origin.md](lab-02-trusted-null-origin.md) | CORS Vulnerability with Trusted Null Origin | Apprentice |
| 03 | [lab-03-trusted-insecure-protocols.md](lab-03-trusted-insecure-protocols.md) | CORS Vulnerability with Trusted Insecure Protocols | Practitioner |
| 04 | [lab-04-internal-network-pivot.md](lab-04-internal-network-pivot.md) | CORS Vulnerability with Internal Network Pivot Attack | Expert |

---

## Resumo das Técnicas

| Misconfiguration | Labs |
|-----------------|------|
| Reflexão dinâmica de qualquer `Origin` | 01 |
| `null` na whitelist → iframe sandboxed | 02 |
| Subdomínio HTTP na whitelist de servidor HTTPS + XSS | 03 |
| CORS como vetor de pivot para rede interna | 04 |

---

## Verificação Rápida no Burp

```http
# Testar reflexão de origem:
GET /accountDetails
Origin: https://qualquer-dominio.com

# Se responder com ACAO: https://qualquer-dominio.com → vulnerável
Access-Control-Allow-Origin: https://qualquer-dominio.com
Access-Control-Allow-Credentials: true

# Testar null:
Origin: null
```
