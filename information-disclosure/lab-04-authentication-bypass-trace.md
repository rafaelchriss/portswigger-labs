# Lab 04 — Authentication Bypass via Information Disclosure

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass  
**Categoria:** Information Disclosure

## Objetivo
Usar o método HTTP TRACE para descobrir um header customizado de bypass, depois acessar o painel admin e deletar carlos.

## Vulnerabilidade
O painel admin é protegido por verificação de IP — só aceita conexões de localhost. Um balanceador de carga interno adiciona o header `X-Custom-IP-Authorization` com o IP real do cliente. O método TRACE, habilitado no servidor, ecoa todos os headers recebidos (incluindo os adicionados internamente), revelando o nome do header secreto.

## Passos para resolver
1. Tente acessar `/admin` — mensagem informa que só é acessível por localhost
2. Envie `TRACE /admin` no Repeater
3. A resposta TRACE ecoa todos os headers da requisição + headers internos adicionados pelo servidor, revelando: `X-Custom-IP-Authorization: SEU_IP_REAL`
4. Agora envie `GET /admin` adicionando o header descoberto com valor `127.0.0.1`
5. Acesse o painel admin com sucesso
6. Delete o usuário carlos

## Payload
```http
TRACE /admin HTTP/1.1
Host: LAB-ID.web-security-academy.net
```

Após descobrir o header, usar:
```http
GET /admin HTTP/1.1
Host: LAB-ID.web-security-academy.net
X-Custom-IP-Authorization: 127.0.0.1
```

Para deletar carlos:
```http
GET /admin/delete?username=carlos HTTP/1.1
Host: LAB-ID.web-security-academy.net
X-Custom-IP-Authorization: 127.0.0.1
```

## Por que funciona
O método HTTP TRACE é projetado para diagnóstico — ele reflete a requisição completa de volta ao cliente, incluindo todos os headers. Isso inclui headers adicionados por proxies e balanceadores de carga intermediários que normalmente seriam invisíveis ao cliente externo. Ao descobrir o nome do header `X-Custom-IP-Authorization` via TRACE, o atacante pode forjá-lo com valor `127.0.0.1` em requisições diretas. O servidor backend confia nesse header para verificar o IP e concede acesso administrativo ao "localhost".
