# Lab 04 — SQL injection UNION attack, finding a column containing text

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text
**Categoria:** SQL Injection

## Objetivo
Descobrir qual coluna retornada pela query contém dados de texto (string), substituindo cada NULL por um valor de texto e observando qual não gera erro. O lab fornece um valor aleatório específico que deve aparecer na resposta.

## Vulnerabilidade
Após determinar o número de colunas (3 neste lab), é necessário identificar quais colunas aceitam dados de texto. Nem todas as colunas aceitam strings — algumas podem conter inteiros ou outros tipos, e a tentativa de injetar texto em coluna numérica gera erro de conversão de tipo.

## Passos para resolver
1. Confirme o número de colunas usando a técnica do Lab 03 — são 3 colunas:
   ```sql
   ' UNION SELECT NULL,NULL,NULL--
   ```
2. O lab exibe na página uma string aleatória que você deve injetar (ex: `'WmCXJG'`).
3. Substitua cada NULL por uma string `'a'` para descobrir qual coluna aceita texto:
   - Teste a 1ª coluna: `' UNION SELECT 'a',NULL,NULL--`
   - Teste a 2ª coluna: `' UNION SELECT NULL,'a',NULL--`
   - Teste a 3ª coluna: `' UNION SELECT NULL,NULL,'a'--`
4. Quando a string `'a'` aparecer na resposta da aplicação, você encontrou a coluna compatível com texto.
5. Substitua `'a'` pelo valor exato fornecido pelo lab.

## Payload
```sql
' UNION SELECT NULL,'WmCXJG',NULL--
```

(substituir `'WmCXJG'` pelo valor exato fornecido pelo lab na posição da coluna que aceitar texto)

URL com payload (exemplo com valor na 2ª coluna):
```
/filter?category=Gifts'+UNION+SELECT+NULL,'WmCXJG',NULL--
```

## Por que funciona
- Nem todas as colunas de uma query aceitam dados de texto. Algumas podem conter inteiros ou outros tipos.
- Se uma coluna espera um inteiro e você injeta uma string, o banco retorna um erro de conversão de tipo como: `"Conversion failed when converting the varchar value 'a' to data type int."`
- Testando cada posição sistematicamente, identifica-se qual coluna é do tipo string.
- Isso é fundamental para ataques subsequentes onde é necessário extrair dados textuais (como senhas).
