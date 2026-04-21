# Lab 06 — Server-Side Prototype Pollution via User JSON

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/prototype-pollution/server-side/lab-server-side-prototype-pollution-via-user-supplied-data  
**Categoria:** Prototype Pollution

## Objetivo
Escalar privilégios de usuário comum para administrador poluindo o protótipo via JSON no body de uma requisição, depois deletar o usuário `carlos`.

## Vulnerabilidade
O endpoint `POST /my-account/change-address` processa JSON do usuário com uma função de mesclagem recursiva insegura no servidor Node.js. A aplicação não sanitiza a chave especial `__proto__`, permitindo que o atacante polua `Object.prototype` no processo do servidor. O gadget `isAdmin` é herdado por todos os objetos de usuário no processo, escalando privilégios.

## Passos para resolver
1. Faça login com `wiener:peter` e acesse "My account".
2. Atualize o endereço e capture a requisição `POST /my-account/change-address` no Burp Proxy. Envie para o Repeater.
3. Observe o body JSON original:
   ```json
   {
     "address_line_1": "Wiener HQ",
     "address_line_2": "One Wiener Way",
     "city": "Wienerville",
     "postcode": "BU1 1RP",
     "country": "UK",
     "sessionId": "...",
     "isAdmin": false
   }
   ```
4. Note a propriedade `isAdmin: false` na resposta — este é o gadget.
5. Envie o payload de prototype pollution.
6. Verifique na resposta que `"isAdmin": true` agora aparece.
7. Recarregue a página no navegador — o link "Admin panel" aparece.
8. Acesse o painel admin e delete o usuário `carlos`.

## Payload / Script
```json
{
  "address_line_1": "Wiener HQ",
  "__proto__": {
    "isAdmin": true
  }
}
```

## Por que funciona
A função de mesclagem recursiva do servidor Node.js itera sobre todas as chaves do JSON recebido. Ao encontrar a chave `__proto__`, em vez de tratá-la como string literal, a linguagem JavaScript acessa o getter do protótipo do objeto alvo. O valor `{"isAdmin": true}` é então escrito em `Object.prototype.isAdmin`. A partir desse momento, todos os objetos criados no processo Node.js que não tenham `isAdmin` definido explicitamente herdarão `true` do protótipo, efetivamente tornando o atacante administrador em todas as verificações de autorização baseadas nessa propriedade.
