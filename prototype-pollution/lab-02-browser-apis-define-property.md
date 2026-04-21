# Lab 02 — Client-Side Prototype Pollution via Browser APIs

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/prototype-pollution/client-side/lab-client-side-prototype-pollution-via-browser-apis  
**Categoria:** Prototype Pollution

## Objetivo
Explorar um gadget específico em `Object.defineProperty()` para executar XSS via prototype pollution.

## Vulnerabilidade
O arquivo `searchLoggerConfigurable.js` usa `Object.defineProperty()` para definir a propriedade `transport_url` no objeto `config`, mas omite o campo `value` no descritor. Quando `value` não é fornecido explicitamente, o descritor de propriedade herda `value` de `Object.prototype`. Poluindo `Object.prototype.value`, o valor injetado é usado como `src` do script criado dinamicamente.

## Passos para resolver
1. Injete uma propriedade de teste para confirmar a fonte de poluição:
   ```
   /?__proto__[foo]=bar
   ```
   Confirme no console do DevTools com `Object.prototype`.
2. Analise o arquivo `searchLoggerConfigurable.js`:
   ```javascript
   Object.defineProperty(config, 'transport_url', {
       configurable: false,
       writable: false
       // FALTA: value: undefined
   });
   ```
3. Injete na propriedade `value` para confirmar o gadget:
   ```
   /?__proto__[value]=foo
   ```
   Verifique na aba Elements que `<script src="foo">` aparece.
4. Envie o payload final.

## Payload / Script
```
/?__proto__[value]=data:,alert(1);
```

## Por que funciona
`Object.defineProperty()` recebe um objeto descritor como terceiro argumento. Quando o campo `value` é omitido do descritor, o JavaScript não usa `undefined` — ele deixa o campo de valor sem definição explícita. Se `Object.prototype.value` foi poluído, o descritor herda esse valor poluído. Diferente do Lab 01 (onde o gadget é a leitura direta de uma propriedade de config), aqui o gadget é específico de uma Browser API que processa descritores de propriedade.
