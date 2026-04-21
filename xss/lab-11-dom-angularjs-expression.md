# Lab 11 — DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-angularjs-expression  
**Categoria:** XSS

## Objetivo
Executar `alert()` usando uma expressão AngularJS quando `<`, `>` e `"` são codificados.

## Vulnerabilidade
A página usa AngularJS (identificado pelo atributo `ng-app` no HTML). O input é refletido dentro de um elemento onde o AngularJS está ativo. As expressões `{{ }}` são processadas e executadas pelo framework, independentemente da codificação de caracteres HTML. Mesmo com `<`, `>` e `"` codificados, o AngularJS avalia expressões JavaScript dentro de `{{ }}`.

## Passos para resolver
1. Acesse o blog e use a busca
2. Observe que `<` e `>` são codificados — não é possível inserir tags HTML
3. Identifique o atributo `ng-app` no HTML da página (indica que AngularJS está ativo)
4. Injete uma expressão AngularJS que execute código JavaScript via o mecanismo de templates

## Payload
```
{{$on.constructor('alert(1)')()}}
```

## Por que funciona
- `{{ }}` é a sintaxe de template do AngularJS para avaliar expressões JavaScript
- `$on` é um objeto disponível no escopo AngularJS
- `.constructor` acessa o construtor de funções (equivalente a `Function`)
- `('alert(1)')` passa a string como corpo da função a ser criada
- `()` no final invoca a função criada, executando `alert(1)`

O AngularJS processa essa expressão antes de renderizar o HTML, bypassando completamente as proteções de codificação de caracteres HTML.
