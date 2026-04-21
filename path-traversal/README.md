# Path Traversal

> Labs do PortSwigger Web Security Academy sobre Path Traversal (Directory Traversal).

## Índice

| # | Arquivo | Nome do Lab | Nível |
|---|---------|-------------|-------|
| 01 | [lab-01-traversal-simples.md](lab-01-traversal-simples.md) | File path traversal, simple case | Apprentice |
| 02 | [lab-02-caminho-absoluto.md](lab-02-caminho-absoluto.md) | File path traversal, traversal sequences blocked with absolute path bypass | Apprentice |
| 03 | [lab-03-strip-nao-recursivo.md](lab-03-strip-nao-recursivo.md) | File path traversal, traversal sequences stripped non-recursively | Practitioner |
| 04 | [lab-04-double-url-encoding.md](lab-04-double-url-encoding.md) | File path traversal, traversal sequences stripped with superfluous URL-decode | Practitioner |
| 05 | [lab-05-validacao-prefixo.md](lab-05-validacao-prefixo.md) | File path traversal, validation of start of path | Practitioner |
| 06 | [lab-06-null-byte-extensao.md](lab-06-null-byte-extensao.md) | File path traversal, validation of file extension with null byte bypass | Practitioner |

## Referência Rápida de Bypasses

| Proteção | Bypass | Payload exemplo |
|----------|--------|----------------|
| Sem proteção | Traversal direto | `../../../etc/passwd` |
| Bloqueia `../` | Caminho absoluto | `/etc/passwd` |
| Remove `../` (não recursivo) | Sequências aninhadas | `....//....//....//etc/passwd` |
| URL decode antes de filtrar | Double URL encoding | `..%252f..%252f..%252fetc/passwd` |
| Exige prefixo de diretório | Prefixo + traversal | `/var/www/images/../../../etc/passwd` |
| Exige extensão específica | Null byte | `../../../etc/passwd%00.png` |
