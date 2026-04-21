# Lab 10 — Exploiting HTTP request smuggling to deliver reflected XSS

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/request-smuggling/exploiting/lab-deliver-reflected-xss  
**Categoria:** HTTP Request Smuggling

## Objetivo
Fazer a vítima receber e executar um `alert(1)` via XSS, explorando o fato de que a aplicação reflete o header `User-Agent` em um campo hidden do formulário de comentários.

## Vulnerabilidade
**CL.TE com XSS via header smugglado**: A aplicação reflete o `User-Agent` no HTML de posts do blog. Normalmente, o atacante não controla o `User-Agent` que a vítima envia. Com smuggling, o atacante injeta uma requisição com `User-Agent` malicioso que é entregue à vítima — sem que ela clique em nenhum link.

## Configuração do Burp Suite
- "Update Content-Length" habilitado
- Protocolo: HTTP/1
- Enviar o payload repetidamente (a vítima simulada faz requisições periodicamente)

## Passos para resolver
1. Identifique um `postId` válido no blog (ex: acessando `/post?postId=5`)
2. Confirme que o `User-Agent` é refletido no HTML (inspecione o fonte da página de comentários)
3. Cole o payload no Repeater
4. Envie repetidamente (a cada ~5 segundos)
5. A vítima simulada faz requisições periodicamente — quando ela acessa o blog enquanto seu smuggled request está no buffer, recebe o XSS
6. O `alert(1)` executa no contexto do site → lab resolvido

## Payload HTTP Raw
```http
POST / HTTP/1.1
Host: SEU-LAB-ID.web-security-academy.net
Content-Type: application/x-www-form-urlencoded
Content-Length: 150
Transfer-Encoding: chunked

0

GET /post?postId=5 HTTP/1.1
User-Agent: a"/><script>alert(1)</script>
Content-Type: application/x-www-form-urlencoded
Content-Length: 5

x=1
```

## Por que funciona
1. **Front-end (CL=150):** encaminha 150 bytes ao back-end
2. **Back-end (TE):** processa chunk `0`, deixa `GET /post?postId=5 HTTP/1.1\r\nUser-Agent: a"/><script>alert(1)</script>...` no socket
3. **Quando a vítima faz qualquer requisição:** o back-end prepend o GET smugglado à requisição da vítima
4. **Resultado:** a vítima recebe a página `/post?postId=5` — não a página que ela pediu
5. O servidor gera o HTML com `User-Agent: a"/><script>alert(1)</script>` refletido:
   ```html
   <input type="hidden" name="userAgent" value="a"/><script>alert(1)</script>">
   ```
6. O script executa no contexto do site (`web-security-academy.net`)

**Vantagem sobre XSS clássico:** Não requer que a vítima clique em um link malicioso. A exploração funciona em qualquer requisição da vítima, incluindo navegação normal pelo site. O `User-Agent` é um header que o navegador envia automaticamente e que o atacante normalmente não controla no contexto da vítima.
