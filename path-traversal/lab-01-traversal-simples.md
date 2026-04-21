# Lab 01 — File path traversal, simple case

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/file-path-traversal/lab-simple
**Categoria:** Path Traversal

## Objetivo
Ler o conteúdo de `/etc/passwd` via parâmetro `filename` do endpoint de carregamento de imagens.

## Vulnerabilidade
O endpoint `GET /image?filename=` constrói um caminho de arquivo concatenando um diretório base com o valor fornecido pelo usuário, sem validação ou sanitização. Sequências `../` permitem ao atacante navegar para fora do diretório de imagens.

## Passos para resolver
1. Navegar para qualquer página de produto que exiba imagens.
2. Localizar uma requisição `GET /image?filename=produto.jpg` no histórico do Burp.
3. Modificar o valor do parâmetro `filename` com o payload abaixo.
4. O conteúdo de `/etc/passwd` aparece no corpo da resposta.

## Payload
```
GET /image?filename=../../../etc/passwd
```

## Por que funciona
O servidor constrói o caminho final como `/var/www/images/../../../etc/passwd`. O sistema operacional resolve as sequências `../` subindo na árvore de diretórios: `/var/www/images/` → `/var/www/` → `/var/` → `/` → `/etc/passwd`. Sem nenhuma validação do input, o servidor lê e retorna o arquivo. Três níveis de `../` são suficientes para sair do webroot na maioria das configurações.
