# Lab 02 — File path traversal, traversal sequences blocked with absolute path bypass

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass
**Categoria:** Path Traversal

## Objetivo
Contornar filtro que bloqueia sequências `../` usando um caminho absoluto direto para ler `/etc/passwd`.

## Vulnerabilidade
A aplicação filtra ou bloqueia a sequência `../` para prevenir traversal, mas não valida se o input é um caminho absoluto. Um caminho absoluto iniciado com `/` vai diretamente ao arquivo desejado sem precisar de sequências de traversal.

## Passos para resolver
1. Confirmar que `../../../etc/passwd` é bloqueado.
2. Substituir pelo payload de caminho absoluto abaixo.
3. O servidor retorna o conteúdo de `/etc/passwd`.

## Payload
```
GET /image?filename=/etc/passwd
```

## Por que funciona
O filtro remove ou rejeita a sequência `../`, mas não verifica se o valor fornecido começa com `/` (caminho absoluto). Quando o servidor constrói o caminho do arquivo usando um valor que já começa com `/`, o sistema operacional ignora o diretório base e usa o caminho absoluto fornecido diretamente. Em sistemas Unix, `/etc/passwd` é sempre esse arquivo, independentemente do diretório atual de trabalho.
