# Lab 09 — Developing a Custom PHP Gadget Chain

**Nível:** Expert  
**URL:** https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-php-deserialization  
**Categoria:** Insecure Deserialization

## Objetivo
Analisar o código-fonte PHP para construir uma gadget chain customizada encadeando `CustomTemplate.__wakeup()` → `DefaultMap.__get()` → `call_user_func()` → `exec()`.

## Vulnerabilidade
Arquivos de backup PHP (`~`) estão expostos. A análise do código revela duas classes com métodos mágicos encadeáveis: `CustomTemplate` com `__wakeup()` que acessa `$this->desc`, e `DefaultMap` com `__get()` que chama `call_user_func($this->callback, $arg)`. Encadeando as duas, é possível executar comandos arbitrários.

## Passos para resolver
1. Faça login com `wiener:peter`
2. Identifique referência a `/cgi-bin/libs/CustomTemplate.php` no mapa do site
3. Acesse `/cgi-bin/libs/CustomTemplate.php~` para obter o código-fonte
4. Analise a cadeia de gadgets:
   ```
   CustomTemplate.__wakeup() 
     → acessa $this->desc 
       → DefaultMap.__get() (quando desc não existe como propriedade)
         → call_user_func($this->callback, $arg)
           → exec("rm /home/carlos/morale.txt")
   ```
5. Construa o payload PHP serializado encadeando as classes
6. Encode em Base64, URL-encode e substitua o cookie de sessão

## Payload
```
O:14:"CustomTemplate":2:{s:17:"default_desc_type";s:26:"rm /home/carlos/morale.txt";s:4:"desc";O:10:"DefaultMap":1:{s:8:"callback";s:4:"exec";}}
```

Análise do payload:
- `CustomTemplate` com `default_desc_type` = o comando a executar
- `desc` = objeto `DefaultMap` com `callback = "exec"`
- Quando `__wakeup()` acessa `desc.default_desc_type`, `DefaultMap.__get()` chama `exec("rm /home/carlos/morale.txt")`

## Por que funciona
`__wakeup()` é invocado automaticamente pelo PHP após `unserialize()`. Ao acessar `$this->desc`, o `__wakeup()` dispara o `__get()` do objeto `DefaultMap` (que é o valor de `desc`). O `DefaultMap.__get()` usa `call_user_func()` com o `callback` definido como `"exec"` e o argumento como `default_desc_type` (que contém o comando). O resultado é a execução de `exec("rm /home/carlos/morale.txt")` como efeito colateral da desserialização do cookie.
