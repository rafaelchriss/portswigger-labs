# Lab 06 — File path traversal, validation of file extension with null byte bypass

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass
**Categoria:** Path Traversal

## Objetivo
Contornar filtro que exige a extensão `.png` no final do filename usando um null byte (`%00`) para terminar a string antes da extensão.

## Vulnerabilidade
A aplicação verifica se o filename termina com `.png`, mas em algumas linguagens e versões (PHP antigo, código C/C++ subjacente), o null byte (`\0`) termina a string. A validação vê a extensão `.png`, mas a função de abertura de arquivo para na posição do null byte.

## Passos para resolver
1. Confirmar que caminhos sem `.png` são rejeitados.
2. Usar o payload com null byte entre o caminho e a extensão falsa.
3. O servidor valida (vê `.png` no final) mas abre `/etc/passwd` (para no null byte).

## Payload
```
GET /image?filename=../../../etc/passwd%00.png
```

## Por que funciona
Em PHP anterior à versão 5.3.4 e em código C/C++ que usa strings terminadas por null (estilo C), o caractere `\0` (null byte, `%00` em URL encoding) marca o fim da string. O mecanismo de validação opera em nível de linguagem de alto nível onde a string é completa (`...passwd\0.png`), e encontra `.png` ao verificar o sufixo — validação passa. A função `fopen()` ou equivalente em C opera com ponteiro de char e para no null byte, abrindo apenas `../../../etc/passwd`. A extensão `.png` fica além do terminador e é ignorada pelo sistema operacional.

**Nota:** Não funciona em PHP >= 5.3.4 nem em linguagens modernas com strings gerenciadas (Java, Python, Ruby, Go).
