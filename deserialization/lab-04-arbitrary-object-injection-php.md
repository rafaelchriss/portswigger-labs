# Lab 04 — Arbitrary Object Injection in PHP

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-arbitrary-object-injection-in-php  
**Categoria:** Insecure Deserialization

## Objetivo
Injetar um objeto da classe `CustomTemplate` que possui `__destruct()` chamando `unlink()` para deletar `/home/carlos/morale.txt`.

## Vulnerabilidade
O site desserializa cookies de sessão sem restrição de classe. A classe `CustomTemplate` tem um método mágico `__destruct()` que é executado automaticamente quando o objeto é destruído (ao final do ciclo de vida do request). Esse método chama `unlink()` no caminho especificado em `lock_file_path`, deletando o arquivo.

## Passos para resolver
1. Faça login com `wiener:peter`
2. Explore o mapa do site no Burp — encontre referência a `/libs/CustomTemplate.php`
3. Acesse `/libs/CustomTemplate.php~` (arquivo de backup do editor de texto)
4. Analise o código-fonte — identifique o método mágico `__destruct()`:
   ```php
   function __destruct() {
       if (file_exists($this->lock_file_path)) {
           unlink($this->lock_file_path);
       }
   }
   ```
5. Construa o payload injetando um objeto `CustomTemplate` com `lock_file_path` apontando para o alvo
6. Encode em Base64 e substitua o cookie de sessão
7. Envie a requisição — durante a desserialização, `__destruct()` é chamado automaticamente

## Payload
```
O:14:"CustomTemplate":1:{s:14:"lock_file_path";s:23:"/home/carlos/morale.txt";}
```

Componentes do payload:
- `O:14:"CustomTemplate"` — Objeto da classe CustomTemplate (14 chars no nome)
- `:1:{...}` — 1 propriedade
- `s:14:"lock_file_path"` — Chave string (14 chars)
- `s:23:"/home/carlos/morale.txt"` — Valor string (23 chars)

## Por que funciona
O PHP executa métodos mágicos automaticamente em momentos específicos do ciclo de vida do objeto. O `__destruct()` é chamado quando o objeto é coletado pelo garbage collector — ou seja, ao final do processamento da requisição. Como o `unserialize()` instancia qualquer classe disponível no código carregado, injetar um `CustomTemplate` faz com que seu `__destruct()` seja inevitavelmente chamado. O `file_exists()` verifica a existência e `unlink()` deleta o arquivo — tudo executado automaticamente pelo PHP.
