# Lab 02 — Unprotected Admin Functionality with Unpredictable URL

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url  
**Categoria:** Access Control

## Objetivo
Descobrir a URL do painel admin via código-fonte JavaScript e deletar `carlos`.

## Vulnerabilidade
O painel administrativo está em uma URL "imprevisível" (com sufixo aleatório), mas essa URL é exposta no código-fonte JavaScript da página principal. O código enviado ao navegador é sempre legível pelo usuário, tornando a "segurança por obscuridade" completamente ineficaz.

## Credenciais
Nenhuma necessária.

## Passos para resolver
1. Acesse a página inicial do laboratório.
2. Abra as ferramentas de desenvolvedor do navegador (F12) ou use o Burp Suite para ver a resposta do servidor.
3. Inspecione o código-fonte da página. Procure por scripts JavaScript que referenciem rotas administrativas.
4. Copie o caminho encontrado (ex: `/admin-a8k3p2`) — o sufixo é diferente em cada instância do lab.
5. Navegue para essa URL diretamente no navegador.
6. Acesse o painel e delete o usuário `carlos`.

## Requisições HTTP chave
```http
GET / HTTP/1.1
Host: seu-lab.web-security-academy.net
```

Trecho do JavaScript encontrado no código-fonte:
```javascript
var isAdmin = false;
if (isAdmin) {
    var adminPanelTag = document.createElement('a');
    adminPanelTag.setAttribute('href', '/admin-a8k3p2');
    adminPanelTag.innerText = 'Admin panel';
    document.getElementById('adminPanelTag').appendChild(adminPanelTag);
}
```

```http
GET /admin-a8k3p2 HTTP/1.1
Host: seu-lab.web-security-academy.net
```

## Por que funciona
Desenvolvedores às vezes expõem URLs "secretas" no JavaScript client-side pensando que a URL aleatória é suficiente para proteger o recurso. Porém, o JavaScript é enviado integralmente ao navegador e pode ser inspecionado por qualquer usuário. A variável `isAdmin = false` impede que o link apareça na UI, mas não remove a URL do código — ela continua presente e acessível.
