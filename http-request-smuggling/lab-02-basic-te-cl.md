# Lab 02 — HTTP request smuggling, basic TE.CL vulnerability

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/request-smuggling/lab-basic-te-cl  
**Categoria:** HTTP Request Smuggling

## Objetivo
Fazer o back-end processar uma requisição com método `GPOST`, demonstrando a vulnerabilidade TE.CL básica.

## Vulnerabilidade
**TE.CL**: O front-end usa `Transfer-Encoding: chunked`, enquanto o back-end usa `Content-Length`. O front-end processa todos os chunks até o `0` e encaminha o corpo completo. O back-end lê apenas `Content-Length` bytes e considera o restante como início de nova requisição.

## Configuração do Burp Suite
- Menu Repeater → **desmarque** "Update Content-Length" (o CL manual de `4` deve ser preservado)
- Protocolo: HTTP/1 no Inspector

## Passos para resolver
1. No Burp Repeater, desmarque "Update Content-Length"
2. Configure o protocolo como HTTP/1
3. Cole o payload abaixo
4. Envie **duas vezes** em sequência
5. A segunda resposta retornará "Unrecognized method GPOST" — lab resolvido

## Payload HTTP Raw
```http
POST / HTTP/1.1
Host: SEU-LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded
Content-length: 4
Transfer-Encoding: chunked

5c
GPOST / HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Content-Length: 15
x=1

0

```

## Por que funciona
- **Front-end (usa TE):** processa ambos os chunks (`5c` e `0`), encaminha tudo ao back-end
- **Back-end (usa CL=4):** lê apenas `5c\r\n` (4 bytes), ignora o restante
- O restante (`GPOST / HTTP/1.1...0\r\n\r\n`) fica no socket do back-end
- **Segunda requisição:** prefixada por `GPOST...` → método inválido

**Nota:** `5c` em hexadecimal = 92 bytes. Esse é o tamanho exato do bloco smugglado: `GPOST / HTTP/1.1\r\nContent-Type: application/x-www-form-urlencoded\r\nContent-Length: 15\r\nx=1\r\n`. Após o `0` final, inclua `\r\n\r\n`.
