# Lab 05 — Client-Side Prototype Pollution via Fetch

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/prototype-pollution/client-side  
**Categoria:** Prototype Pollution

## Objetivo
Explorar prototype pollution injetada através de parâmetros processados por funções `fetch()` que herdam configuração do protótipo poluído.

## Vulnerabilidade
Algumas implementações que usam `fetch()` com objetos de configuração derivados de entrada do usuário são vulneráveis quando as propriedades desses objetos são herdadas do protótipo poluído. Se a aplicação constrói um objeto de configuração para `fetch()` a partir de dados controlados pelo usuário (via query string ou JSON), um atacante pode poluir o protótipo para injetar headers, body ou outras opções de requisição.

## Passos para resolver
1. Identifique a fonte de prototype pollution no código JavaScript da aplicação (geralmente um parser de query string ou de fragmento de URL).
2. Injete uma propriedade de teste para confirmar a poluição:
   ```
   /?__proto__[foo]=bar
   ```
3. Analise o código JavaScript que utiliza `fetch()` com configuração dinâmica:
   ```javascript
   fetch(url, config)
   // onde config pode herdar propriedades do protótipo poluído
   ```
4. Identifique o gadget — por exemplo, a propriedade `headers` ou `body` sendo lida do objeto de configuração.
5. Injete o payload para manipular headers da requisição fetch:
   ```
   /?__proto__[headers][x-custom-header]=injected-value
   ```
6. Use o DOM Invader para automação se o gadget não for imediatamente óbvio.

## Payload / Script
```
/?__proto__[headers][x-custom-header]=injected-value
```

Para confirmar poluição e encontrar gadgets via DOM Invader:
```javascript
// No console do DevTools para verificar poluição:
Object.prototype
// Procure pela propriedade injetada
```

## Por que funciona
O objeto de configuração passado para `fetch(url, config)` é tipicamente criado via mesclagem ou spread de parâmetros de usuário. Quando `Object.prototype` é poluído com propriedades como `headers`, qualquer objeto de configuração sem essa propriedade explícita a herda. O browser então usa esses headers herdados nas requisições fetch, permitindo ao atacante injetar headers arbitrários, manipular o corpo da requisição ou alterar outras opções de fetch sem que o código da aplicação perceba a origem maliciosa dos valores.
