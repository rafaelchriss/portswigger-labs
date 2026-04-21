# Lab 01 — Remote Code Execution via Web Shell Upload

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/file-upload/lab-file-upload-remote-code-execution-via-web-shell-upload  
**Categoria:** File Upload

## Objetivo

Fazer upload de um web shell PHP e usá-lo para ler o conteúdo de `/home/carlos/secret`, depois submeter o valor como solução do lab.

## Vulnerabilidade

O servidor aceita qualquer arquivo sem validar extensão ou tipo MIME. Arquivos `.php` são armazenados diretamente no diretório de avatares e executados pelo interpretador PHP quando acessados via browser.

## Passos para resolver

1. Faça login com `wiener:peter`
2. Acesse "My Account" → seção de upload de avatar
3. Crie o arquivo `shell.php` com o payload abaixo
4. Faça upload do arquivo normalmente
5. Intercepte no Burp e confirme que o servidor respondeu com 200 e armazenou em `/files/avatars/shell.php`
6. Navegue até `GET /files/avatars/shell.php`
7. A resposta conterá o segredo de Carlos — copie e submeta

## Payload / Arquivo malicioso

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

## Por que funciona

O servidor não implementa nenhuma validação de extensão ou tipo de conteúdo. O diretório `/files/avatars/` está configurado para executar PHP, portanto qualquer arquivo `.php` enviado é interpretado como código pelo servidor. Não há nenhuma barreira entre o upload e a execução.
