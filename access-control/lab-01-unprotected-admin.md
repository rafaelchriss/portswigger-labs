# Lab 01 — Unprotected Admin Functionality

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality  
**Categoria:** Access Control

## Objetivo
Acessar o painel administrativo e deletar o usuário `carlos`.

## Vulnerabilidade
O painel administrativo está exposto publicamente sem qualquer proteção de autenticação. A URL pode ser descoberta via `robots.txt`. A aplicação confia que o `robots.txt` manterá a URL secreta dos usuários maliciosos, mas isso é segurança por obscuridade — qualquer pessoa pode ler o `robots.txt`.

## Credenciais
Nenhuma necessária (acesso sem autenticação).

## Passos para resolver
1. Acesse o laboratório e navegue até o arquivo `robots.txt`.
2. Observe a entrada `Disallow` que revela o caminho do painel admin.
3. Navegue diretamente para a URL revelada (`/administrator-panel`).
4. No painel administrativo, localize a opção para deletar usuários.
5. Clique em "Delete" ao lado do usuário `carlos`.

## Requisições HTTP chave
```http
GET /robots.txt HTTP/1.1
Host: seu-lab.web-security-academy.net
```

Resposta esperada:
```
User-agent: *
Disallow: /administrator-panel
```

```http
GET /administrator-panel HTTP/1.1
Host: seu-lab.web-security-academy.net
```

## Por que funciona
A aplicação lista o caminho do painel administrativo no `robots.txt` para impedir que motores de busca o indexem. Porém, o `robots.txt` é um arquivo público acessível a qualquer pessoa. Qualquer usuário mal-intencionado pode ler o arquivo e descobrir URLs "secretas" que a aplicação tenta ocultar. Segurança por obscuridade não é controle de acesso.
