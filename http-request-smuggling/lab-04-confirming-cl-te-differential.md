# Lab 04 — HTTP request smuggling, confirming a CL.TE vulnerability via differential responses

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/request-smuggling/lab-confirming-cl-te-via-differential-responses  
**Categoria:** HTTP Request Smuggling

## Objetivo
Confirmar a vulnerabilidade CL.TE obtendo uma resposta 404 em uma requisição normal, usando o método de respostas diferenciais.

## Vulnerabilidade
**CL.TE com detecção via differential response**: Após contaminar o buffer do back-end com uma requisição de ataque, a próxima requisição normal recebe uma resposta anômala (404), confirmando o smuggling sem ambiguidade. Este método é mais conclusivo que timing attacks.

## Configuração do Burp Suite
- Protocolo: HTTP/1
- As duas requisições devem ser enviadas em **conexões separadas**
- Envie a requisição normal imediatamente após a de ataque

## Passos para resolver
1. Abra dois tabs no Burp Repeater
2. **Tab 1 (ataque):** cole a Requisição 1 abaixo
3. **Tab 2 (normal):** cole a Requisição 2 abaixo
4. Envie Tab 1 (nova conexão)
5. Imediatamente envie Tab 2 (nova conexão)
6. Se Tab 2 retornar 404 → vulnerabilidade CL.TE confirmada, lab resolvido

## Payload HTTP Raw

### Requisição 1 — Ataque (nova conexão)
```http
POST / HTTP/1.1
Host: SEU-LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded
Content-Length: 35
Transfer-Encoding: chunked

0

GET /404 HTTP/1.1
X-Ignore: X
```

### Requisição 2 — Normal (nova conexão, imediatamente após)
```http
GET / HTTP/1.1
Host: SEU-LAB-ID.web-security-academy.net
```

## Por que funciona
1. **Requisição 1:** Front-end (CL=35) encaminha 35 bytes ao back-end. Back-end (TE) processa chunk `0` como fim — mas `GET /404 HTTP/1.1\r\nX-Ignore: X` fica no socket
2. **Requisição 2:** O back-end "cola" o prefixo acumulado (`GET /404 HTTP/1.1\r\nX-Ignore: X`) ao início da nova requisição GET
3. O back-end vê: `GET /404 HTTP/1.1\r\nX-Ignore: XGET / HTTP/1.1...`
4. Tenta processar `GET /404` → retorna 404
5. A resposta 404 é entregue ao cliente da requisição 2 (que esperava GET /)

**Regra crítica:** NUNCA envie as duas requisições pela mesma conexão TCP — isso quebraria a detecção diferencial. Use conexões completamente separadas.
