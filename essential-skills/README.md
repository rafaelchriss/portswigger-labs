# Essential Skills — PortSwigger Labs

Habilidades transversais necessárias para exploração avançada: uso direcionado do Burp Scanner durante testes manuais e técnicas de ofuscação de ataques via encoding para bypass de WAFs e filtros.

## Índice de Labs

| # | Lab | Nível | Técnica Principal |
|---|-----|-------|-------------------|
| 01 | [Discovering Vulnerabilities Quickly with Targeted Scanning](lab-01-targeted-scanning.md) | Practitioner | Burp Scanner direcionado em endpoint específico (XXE) |
| 02 | [Scanning Non-Standard Data Structures](lab-02-non-standard-data-structures.md) | Practitioner | "Scan selected insertion point" em cookie não padrão |
| 03 | [SQL Injection with Filter Bypass via XML Encoding](lab-03-sql-injection-xml-encoding.md) | Practitioner | XML entity encoding para bypass de WAF em SQLi |

## Técnicas de Encoding para Bypass de WAF

```
1. XML Entity Encoding (decimal):  UNION → &#85;&#78;&#73;&#79;&#78;
2. XML Entity Encoding (hex):       UNION → &#x55;&#x4e;&#x49;&#x4f;&#x4e;
3. HTML Entity Encoding:            < → &lt;  " → &quot;
4. URL Encoding:                    ' → %27   SPACE → %20
5. Double URL Encoding:             ' → %2527  / → %252f
6. Case variation:                  UNION → uNiOn, UnIoN
7. Comentários SQL:                 UNION → UN/**/ION
8. Whitespace alternativo:          UNION SELECT → UNION%09SELECT (tab)
```

## Extensões Burp Suite Úteis

| Extensão | Uso |
|----------|-----|
| **Hackvertor** | Encoding/decoding avançado, bypass de WAF |
| **Turbo Intruder** | Requisições paralelas, race conditions |
| **Upload Scanner** | Automatiza testes de upload de arquivos |
| **Param Miner** | Descobre parâmetros escondidos em cache |

## Endpoints Prioritários para Scan Direcionado

```
- Funcionalidades de busca/filtro com parâmetros
- APIs REST com parâmetros de ID
- Formulários com dados XML/JSON
- Verificações de estoque/preço
- Importação/exportação de dados
```
