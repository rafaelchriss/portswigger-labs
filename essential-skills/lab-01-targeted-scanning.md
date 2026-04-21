# Lab 01 — Discovering Vulnerabilities Quickly with Targeted Scanning

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning  
**Categoria:** Essential Skills

## Objetivo

Usar o Burp Scanner de forma cirúrgica em um endpoint específico suspeito para descobrir e explorar uma vulnerabilidade XXE na funcionalidade de verificação de estoque.

## Vulnerabilidade

A funcionalidade de verificação de estoque aceita dados XML e contém uma injeção XXE (XML External Entity). O Burp Scanner padrão em modo de varredura completa pode ser lento; a abordagem correta é direcionar o scan para o endpoint específico suspeito, economizando tempo e foco.

## Passos para resolver

1. Faça login e explore a aplicação manualmente
2. Identifique endpoints que processam dados do usuário (parâmetros de busca, IDs, formulários)
3. No Burp Proxy History, encontre a requisição de verificação de estoque
4. Clique com botão direito na requisição → "Do active scan"
5. O Burp Scanner fará scan direcionado naquele endpoint específico
6. Verifique os resultados em Target → Issues
7. Identifique a vulnerabilidade XXE reportada
8. Explore manualmente com o payload XXE abaixo

Endpoints prioritários para scan direcionado:

```
- Funcionalidades de busca/filtro com parâmetros
- APIs REST com parâmetros de ID
- Formulários com dados XML/JSON
- Verificações de estoque/preço
- Importação/exportação de dados
```

## Payload / Arquivo malicioso

Payload XXE para leitura de arquivo local (injetar no campo `productId`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE stockCheck [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
<stockCheck>
    <productId>&xxe;</productId>
    <storeId>1</storeId>
</stockCheck>
```

## Por que funciona

O parser XML do servidor processa entidades externas sem desabilitá-las (feature insegura habilitada por padrão em muitas bibliotecas XML). A entidade `&xxe;` é expandida para o conteúdo do arquivo referenciado (`file:///etc/passwd`) antes que a aplicação processe o valor de `productId`. O resultado é exfiltração de arquivos locais do servidor via resposta HTTP normal. O scan direcionado é eficaz porque concentra os vetores de teste em um único ponto de entrada, reduzindo ruído e aumentando a precisão de detecção.
