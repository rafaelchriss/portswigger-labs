# Lab 01 — HTTP request smuggling, basic CL.TE vulnerability

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/request-smuggling/lab-basic-cl-te  
**Categoria:** HTTP Request Smuggling

## Objetivo
Fazer o back-end processar uma requisição com método `GPOST`, demonstrando a vulnerabilidade CL.TE básica.

## Vulnerabilidade
**CL.TE**: O front-end usa `Content-Length` para determinar o fim da requisição, enquanto o back-end usa `Transfer-Encoding: chunked`. O front-end encaminha exatamente N bytes ao back-end. O back-end processa o chunk `0` como fim da requisição, mas os bytes restantes ficam no socket e se tornam prefixo da próxima requisição.

## Configuração do Burp Suite
- Burp Repeater → Inspector → Request attributes → protocolo: **HTTP/1**
- Menu Repeater: deixe "Update Content-Length" **habilitado** (o CL deve ser preciso)

## Passos para resolver
1. Abra o Burp Suite e intercepte uma requisição para o lab
2. Envie a requisição para o Repeater
3. Configure o protocolo como HTTP/1 no Inspector
4. Cole o payload abaixo no Repeater
5. Envie a requisição **duas vezes** em sequência
6. A segunda resposta retornará "Unrecognized method GPOST" — lab resolvido

## Payload HTTP Raw
```http
POST / HTTP/1.1
Host: SEU-LAB-ID.web-security-academy.net
Connection: keep-alive
Content-Type: application/x-www-form-urlencoded
Content-Length: 6
Transfer-Encoding: chunked

0

G
```

## Por que funciona
- **Front-end (usa CL=6):** encaminha exatamente 6 bytes (`0\r\n\r\nG`) ao back-end
- **Back-end (usa TE):** processa o chunk `0` como fim da requisição; o byte `G` fica no socket
- **Segunda requisição:** o back-end recebe `GPOST / HTTP/1.1...` — método inválido
- **Resultado:** back-end retorna `HTTP/1.1 403 Forbidden` com corpo `"Unrecognized method GPOST"`

O "G" foi prefixado ao "POST" da segunda requisição legítima, demonstrando o desalinhamento entre front-end e back-end na interpretação dos limites das requisições.
