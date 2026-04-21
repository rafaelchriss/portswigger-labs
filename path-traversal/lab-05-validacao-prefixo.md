# Lab 05 — File path traversal, validation of start of path

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path
**Categoria:** Path Traversal

## Objetivo
Contornar filtro que exige que o caminho comece com `/var/www/images`, usando o prefixo exigido seguido de sequências de traversal.

## Vulnerabilidade
A aplicação valida apenas o início do caminho fornecido, sem verificar o caminho resolvido final. Incluir o prefixo exigido seguido de `../` sequências permite sair do diretório aprovado após passar pela validação.

## Passos para resolver
1. Confirmar que caminhos sem `/var/www/images` são rejeitados.
2. Usar o payload que inclui o prefixo exigido seguido de traversal.
3. O servidor aceita o input (passa na validação de prefixo) mas lê `/etc/passwd`.

## Payload
```
GET /image?filename=/var/www/images/../../../etc/passwd
```

## Por que funciona
O filtro verifica: "o caminho começa com `/var/www/images`?" — sim, passa. Mas o filesystem resolve o caminho completo: `/var/www/images/../../../` equivale a subir três níveis a partir de `/var/www/images/`, chegando à raiz `/`. Portanto o caminho final resolvido é `/etc/passwd`. A validação de prefixo protege apenas contra inputs que não contêm o prefixo — não contra inputs que o contêm mas depois escapam dele.
