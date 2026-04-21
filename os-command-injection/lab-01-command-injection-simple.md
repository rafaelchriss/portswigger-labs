# Lab 01 — OS command injection, simple case

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/os-command-injection/lab-simple
**Categoria:** OS Command Injection

## Objetivo
Executar o comando `whoami` via parâmetro `productId` na requisição de verificação de estoque, com o resultado aparecendo diretamente na resposta HTTP.

## Vulnerabilidade
A aplicação passa o valor do parâmetro `productId` diretamente para um comando de sistema operacional (ex.: um script shell que consulta estoque por ID) sem sanitização. Metacaracteres shell como `|` permitem encadear comandos adicionais.

## Passos para resolver
1. Abrir a funcionalidade de verificação de estoque de qualquer produto.
2. Interceptar a requisição `POST /product/stock` com o Burp Suite.
3. Modificar o valor de `productId` com o payload abaixo.
4. Enviar a requisição — a saída de `whoami` aparece na resposta.

## Payload
```
productId=1|whoami&storeId=1
```

**Alternativas:**
```
productId=1;whoami
productId=1 & whoami &
productId=$(whoami)
```

## Por que funciona
O servidor executa algo como `stockcheck.sh 1 1` onde os parâmetros vêm diretamente do request. Ao injetar `1|whoami`, o comando executado torna-se `stockcheck.sh 1|whoami`, onde `|` é o pipe do shell — a saída do primeiro comando (`stockcheck.sh 1`) é ignorada e o resultado de `whoami` é retornado. O separador `|` funciona em Unix e Windows, tornando-o um dos mais portáveis.
