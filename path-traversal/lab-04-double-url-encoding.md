# Lab 04 — File path traversal, traversal sequences stripped with superfluous URL-decode

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode
**Categoria:** Path Traversal

## Objetivo
Contornar filtro que decodifica URL e depois remove `../`, usando double URL encoding para passar no filtro e chegar ao filesystem como traversal válido.

## Vulnerabilidade
A aplicação decodifica o URL encoding do input e depois verifica a presença de `../`. Com double encoding, o filtro vê uma string que ainda não é `../` após a primeira decodificação — mas o sistema operacional decodifica novamente ao processar o caminho, resultando em traversal.

## Passos para resolver
1. Confirmar que `../../../etc/passwd` e `%2e%2e%2f` são bloqueados.
2. Usar double encoding: `%252f` é `%2f` depois de um decode, e `/` depois de dois.
3. O servidor decodifica duas vezes ao longo do processamento, chegando em `../../../etc/passwd`.

## Payload
```
GET /image?filename=..%252f..%252f..%252fetc/passwd
```

**Explicação do encoding:**
- `%252f` → primeira decodificação → `%2f` (filtro vê `..%2f`, não reconhece como `../`)
- `%2f` → segunda decodificação (pelo filesystem ou framework) → `/`
- Resultado para o filesystem: `../../../etc/passwd`

**Alternativas:**
```
%2e%2e%2f (../  em URL encoding simples)
%2e%2e/ (../ parcialmente encoded)
..%c0%af (encoding UTF-8 inválido de /)
..%ef%bc%8f (fullwidth solidus)
```

## Por que funciona
O pipeline de processamento decodifica a URL em duas etapas distintas: o framework web decodifica o path da URL primeiro (transformando `%252f` em `%2f`), e depois o código de sanitização procura por `../` — não encontra porque a barra ainda está encoded. Em seguida, quando o caminho é passado para a função de abertura de arquivo, o sistema operacional ou a linguagem decodifica novamente (`%2f` → `/`), reconstituindo o traversal.
