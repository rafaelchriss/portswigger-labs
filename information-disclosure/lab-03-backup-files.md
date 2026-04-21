# Lab 03 — Source Code Disclosure via Backup Files

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files  
**Categoria:** Information Disclosure

## Objetivo
Descobrir um arquivo de backup com código-fonte contendo a senha do banco de dados PostgreSQL hardcoded.

## Vulnerabilidade
O arquivo `robots.txt` revela um diretório `/backup` que contém arquivos de backup do código-fonte (`.bak`). Esses arquivos foram gerados por ferramentas de desenvolvimento e não deveriam existir em produção. O código-fonte contém a senha do banco de dados hardcoded na string de conexão.

## Passos para resolver
1. Acesse o arquivo `robots.txt`: `GET /robots.txt`
2. Observe a entrada disallowed: `Disallow: /backup`
3. Navegue para `/backup` mesmo sendo bloqueado para bots
4. Veja o índice do diretório — localize `ProductTemplate.java.bak`
5. Baixe o arquivo: `GET /backup/ProductTemplate.java.bak`
6. Busque pela string de conexão com o banco:
   ```java
   String connectionString = "jdbc:postgresql://db:5432/academy?user=postgres&password=SENHA_AQUI";
   ```
7. Submeta a senha para concluir o lab

## Payload
```
GET /robots.txt HTTP/1.1
Host: LAB-ID.web-security-academy.net

GET /backup/ProductTemplate.java.bak HTTP/1.1
Host: LAB-ID.web-security-academy.net
```

Arquivos de backup comuns a verificar:
```
/backup/
/.bak
/source.zip
/src.tar.gz
index.php.bak
config.php~
database.yml.bak
```

## Por que funciona
O `robots.txt` existe para instruir crawlers sobre quais diretórios não indexar — mas não é um mecanismo de segurança. Humanos e atacantes leem `robots.txt` exatamente para descobrir diretórios "ocultos". Arquivos de backup como `.bak` são criados por editores de texto (ex: `vim` cria `arquivo~`), ferramentas de CI ou processos de deploy mal configurados. Esses arquivos são servidos diretamente pelo servidor web como texto puro, expondo código-fonte com credenciais hardcoded que deveriam ser gerenciadas via variáveis de ambiente.
