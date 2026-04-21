# Lab 04 — Web Shell Upload via Extension Blacklist Bypass

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass  
**Categoria:** File Upload

## Objetivo

Contornar uma blacklist de extensões PHP fazendo upload de um arquivo `.htaccess` malicioso que mapeia uma extensão personalizada para execução PHP, depois fazer upload do web shell com essa extensão.

## Vulnerabilidade

O servidor usa uma blacklist de extensões (`.php`, `.php3`, `.php5` etc.) mas permite upload de arquivos de configuração Apache (`.htaccess`). Um `.htaccess` com a diretiva `AddType` instrui o Apache a tratar qualquer extensão arbitrária como PHP executável.

## Passos para resolver

**Etapa 1 — Upload do .htaccess malicioso**

1. Faça login com `wiener:peter`
2. Intercepte a requisição de upload no Burp
3. Substitua o arquivo pelos dados abaixo:
   - Nome: `.htaccess`
   - Content-Type: `text/plain`
4. Envie a requisição — o servidor aceita `.htaccess` pois não está na blacklist

**Etapa 2 — Upload do Web Shell com extensão customizada**

5. Faça um novo upload com:
   - Nome: `shell.l33t`
   - Content-Type: `image/jpeg` (ou qualquer tipo aceito)
6. Acesse `GET /files/avatars/shell.l33t`
7. O Apache lê o `.htaccess`, interpreta `.l33t` como PHP e executa o script

## Payload / Arquivo malicioso

Conteúdo do arquivo `.htaccess`:

```
AddType application/x-httpd-php .l33t
```

Conteúdo do arquivo `shell.l33t`:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

Extensões alternativas PHP que podem funcionar sem precisar de .htaccess:

```
.php3, .php4, .php5, .php7, .php8
.phtml, .phar, .phps
.shtml (para Apache SSI)
```

## Por que funciona

O Apache lê arquivos `.htaccess` automaticamente em cada diretório antes de servir qualquer requisição nele. A diretiva `AddType application/x-httpd-php .l33t` instrui o Apache a passar todo arquivo com extensão `.l33t` pelo interpretador PHP — exatamente como faria com `.php`. A blacklist protege apenas extensões conhecidas, tornando-a inerentemente incompleta diante de extensões customizadas habilitadas via configuração.
