# Lab 02 — Information Disclosure on Debug Page

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page  
**Categoria:** Information Disclosure

## Objetivo
Acessar a página de debug `phpinfo.php` e extrair a variável de ambiente `SECRET_KEY`.

## Vulnerabilidade
Uma página de debug (`phpinfo.php`) foi deixada acessível em produção e é referenciada em um comentário HTML no código-fonte da página inicial. A página expõe variáveis de ambiente sensíveis, incluindo a `SECRET_KEY` usada para assinar cookies ou tokens de sessão.

## Passos para resolver
1. Navegue até a página inicial
2. Abra o código-fonte da página (Ctrl+U) ou use o Burp para analisar a resposta
3. Localize um comentário HTML referenciando a página de debug:
   ```html
   <!-- <a href=/cgi-bin/phpinfo.php>Debug</a> -->
   ```
4. Acesse diretamente: `GET /cgi-bin/phpinfo.php`
5. Use Ctrl+F para buscar `SECRET_KEY` na página
6. Copie o valor da variável e submeta

## Payload
```
GET /cgi-bin/phpinfo.php HTTP/1.1
Host: LAB-ID.web-security-academy.net
```

O que buscar no phpinfo:
```
SECRET_KEY          — chaves secretas de aplicação
DATABASE_PASSWORD   — credenciais de banco
AWS_ACCESS_KEY      — credenciais de nuvem
```

## Por que funciona
O `phpinfo()` é uma função PHP de diagnóstico que imprime todas as informações do ambiente de execução, incluindo variáveis de ambiente (`$_ENV`), configurações do php.ini, extensões carregadas e caminhos do sistema. Variáveis de ambiente como `SECRET_KEY` são frequentemente injetadas via sistema operacional ou Docker e ficam visíveis no phpinfo. Com a `SECRET_KEY`, o atacante pode forjar cookies ou tokens de sessão assinados, como demonstrado no Lab 06 de Deserialization.
