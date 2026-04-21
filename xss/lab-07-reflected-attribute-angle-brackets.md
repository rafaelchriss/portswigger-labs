# Lab 07 — Reflected XSS into attribute with angle brackets HTML-encoded

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded  
**Categoria:** XSS

## Objetivo
Executar `alert()` injetando dentro de um atributo HTML onde `<` e `>` são codificados.

## Vulnerabilidade
O input é refletido dentro do valor de um atributo `value` de um input HTML. Os colchetes angulares `<` e `>` são codificados como `&lt;` e `&gt;`, impedindo a inserção de novas tags. Porém, as aspas duplas não são codificadas, permitindo fechar o atributo atual e adicionar novos atributos ao elemento.

```html
<input type="text" value="[INPUT DO USUÁRIO]" name="search">
```

## Passos para resolver
1. Acesse o blog e use a busca
2. Observe que `<` e `>` são codificados na resposta
3. Injete um payload que feche o atributo `value` e adicione um event handler com `autofocus`

## Payload
```
" onfocus=alert(1) autofocus x="
```

## Por que funciona
O HTML resultante fica:
```html
<input type="text" value="" onfocus=alert(1) autofocus x="" name="search">
```
- A primeira `"` fecha o atributo `value`
- `onfocus=alert(1)` é adicionado como novo atributo de evento
- `autofocus` faz o elemento receber foco automaticamente ao carregar a página, disparando `onfocus` sem interação do usuário
- `x="` e a `"` original do código fecham a sintaxe, evitando erros de parsing
