# Lab 03 — File path traversal, traversal sequences stripped non-recursively

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively
**Categoria:** Path Traversal

## Objetivo
Contornar filtro que remove `../` uma única vez (não de forma recursiva) usando sequências aninhadas.

## Vulnerabilidade
A aplicação remove a sequência `../` do input, mas faz isso apenas uma vez — sem verificar se a remoção expôs uma nova ocorrência de `../`. Sequências aninhadas como `....//` reconstituem `../` após uma passagem do filtro.

## Passos para resolver
1. Confirmar que `../../../etc/passwd` é bloqueado/sanitizado.
2. Usar o payload com sequências aninhadas abaixo.
3. O servidor retorna o conteúdo de `/etc/passwd`.

## Payload
```
GET /image?filename=....//....//....//etc/passwd
```

**Variações:**
```
....\/....\/....\/etc/passwd
..././..././..././etc/passwd
```

## Por que funciona
O filtro remove todas as ocorrências de `../` em uma única passagem sobre a string. A sequência `....//` contém `../` embutido: ao remover `../` de `....//`, o resultado é `../` (os dois pontos extras e a barra extra se combinam após a remoção). Como o filtro não itera, esse novo `../` passa sem ser detectado. O filesystem então processa a sequência resultante como traversal normal.
