# Lab 08 — Developing a Custom Gadget Chain for Java Deserialization

**Nível:** Expert  
**URL:** https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization  
**Categoria:** Insecure Deserialization

## Objetivo
Analisar o código-fonte Java disponível para construir uma gadget chain customizada que explora SQL injection via `readObject()` para extrair a senha do administrador.

## Vulnerabilidade
Arquivos de backup Java (`.java`) estão expostos no servidor. O método `readObject()` da classe `ProductTemplate` injeta o atributo `id` diretamente em uma query SQL sem sanitização, criando uma SQL injection que pode ser explorada durante a desserialização do cookie.

## Passos para resolver
1. Faça login com `wiener:peter` — o cookie contém objeto Java serializado
2. Localize arquivos de backup no mapa do site: `/backup/AccessTokenUser.java` e `/backup/ProductTemplate.java`
3. Analise `ProductTemplate.java` — o método `readObject()` injeta o atributo `id` numa query SQL sem sanitização
4. Crie um programa Java para serializar um `ProductTemplate` com `id` malicioso
5. Fase 1 — Confirmar SQL injection: use `id = '` (apóstrofo simples) → erro revela estrutura
6. Fase 2 — Enumerar colunas: teste com `UNION SELECT NULL` até encontrar 8 colunas
7. Fase 3 — Extrair senha via erro de tipo CAST
8. Faça login como `administrator` com a senha extraída
9. Acesse `/admin` e delete o usuário carlos

## Payload
```sql
' UNION SELECT NULL, NULL, NULL, CAST(password AS numeric), NULL, NULL, NULL, NULL FROM users--
```

Serialização Java do ProductTemplate com o payload SQL no campo `id`:
```java
ProductTemplate pt = new ProductTemplate("PAYLOAD_SQL_AQUI");
// Serialize e encode em Base64
```

## Por que funciona
O método `readObject()` do Java é chamado automaticamente durante a desserialização. A implementação de `ProductTemplate.readObject()` usa o valor de `this.id` diretamente numa query SQL concatenada (sem prepared statements). Ao serializar um objeto com `id` contendo SQL malicioso, o atacante controla a query executada durante a desserialização. O `CAST(password AS numeric)` provoca um erro de tipo que inclui o valor da senha na mensagem de erro retornada, extraindo credenciais do banco de dados.
