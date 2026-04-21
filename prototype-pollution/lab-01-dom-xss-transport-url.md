# Lab 01 — DOM XSS via Client-Side Prototype Pollution

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/prototype-pollution/client-side/lab-client-side-prototype-pollution-via-browser-apis  
**Categoria:** Prototype Pollution

## Objetivo
Chamar `alert()` explorando prototype pollution no lado do cliente através do gadget `transport_url` no arquivo `searchLogger.js`.

## Vulnerabilidade
O script `searchLogger.js` lê a propriedade `transport_url` de um objeto de configuração. Como essa propriedade não está definida explicitamente, é herdada de `Object.prototype`. Se o protótipo for poluído via query string, o valor injetado é usado como `src` de um elemento `<script>` criado dinamicamente.

## Passos para resolver
1. Acesse o lab e abra o DevTools do navegador (F12).
2. No console, tente poluir `Object.prototype` via query string:
   ```
   /?__proto__[foo]=bar
   ```
   Execute `Object.prototype` no console e confirme que `foo: "bar"` aparece no protótipo.
3. Vá para a aba **Sources** e analise o arquivo `searchLogger.js`. Procure pelo padrão:
   ```javascript
   let transport_url = config.transport_url || defaults.transport_url;
   let script = document.createElement('script');
   script.src = `${transport_url}/example.js`;
   document.body.appendChild(script);
   ```
4. Injete o gadget para confirmar:
   ```
   /?__proto__[transport_url]=foo
   ```
   Na aba **Elements**, confirme que um `<script src="foo">` foi inserido.
5. Envie o payload final.

## Payload / Script
```
/?__proto__[transport_url]=data:,alert(document.domain);//
```

## Por que funciona
`config.transport_url` não está definido explicitamente no objeto, então o motor JavaScript sobe a cadeia de protótipos até `Object.prototype`, que foi poluído via query string. O parser da aplicação converte `__proto__` da URL em acesso ao getter do protótipo durante a mesclagem de objetos. O URI `data:` permite executar JavaScript inline como fonte de script. O `//` no final comenta o restante do `src` original (`/example.js`), evitando erros de sintaxe.
