# Insecure Deserialization — Índice de Labs

**Total:** 10 labs | **Linguagens:** PHP, Java, Ruby

Insecure Deserialization ocorre quando dados controláveis pelo usuário são desserializados pela aplicação. Permite manipular objetos, injetar dados maliciosos e acionar gadget chains que executam código arbitrário.

**Identificação:**
- PHP: cookie começa com `O:` (objeto serializado)
- Java: cookie em Base64 começa com `rO0AB` (magic bytes `ac ed`)
- Ruby: objeto Marshal serializado

---

| # | Arquivo | Nome | Nível | Técnica |
|---|---------|------|-------|---------|
| 01 | [lab-01-modifying-serialized-objects.md](lab-01-modifying-serialized-objects.md) | Modifying Serialized Objects | Apprentice | Alterar `b:0` → `b:1` em objeto PHP |
| 02 | [lab-02-modifying-serialized-data-types.md](lab-02-modifying-serialized-data-types.md) | Modifying Serialized Data Types | Practitioner | PHP loose comparison: `0 == "string"` → true |
| 03 | [lab-03-using-application-functionality.md](lab-03-using-application-functionality.md) | Using Application Functionality | Practitioner | avatar_link → path traversal via delete de conta |
| 04 | [lab-04-arbitrary-object-injection-php.md](lab-04-arbitrary-object-injection-php.md) | Arbitrary Object Injection in PHP | Practitioner | CustomTemplate.__destruct() → unlink() |
| 05 | [lab-05-java-deserialization-commons.md](lab-05-java-deserialization-commons.md) | Java Deserialization with Apache Commons | Expert | ysoserial CommonsCollections4 → RCE |
| 06 | [lab-06-php-prebuilt-gadget-chain.md](lab-06-php-prebuilt-gadget-chain.md) | PHP Deserialization with Pre-built Gadget Chain | Expert | PHPGGC Symfony/RCE4 + HMAC-SHA1 com SECRET_KEY |
| 07 | [lab-07-ruby-gadget-chain.md](lab-07-ruby-gadget-chain.md) | Ruby Deserialization with Documented Gadget Chain | Expert | Marshal + gadget chain universal Ruby 2.x-3.x |
| 08 | [lab-08-custom-gadget-chain-java.md](lab-08-custom-gadget-chain-java.md) | Custom Gadget Chain for Java Deserialization | Expert | ProductTemplate.readObject() → SQLi → extração de senha |
| 09 | [lab-09-custom-gadget-chain-php.md](lab-09-custom-gadget-chain-php.md) | Custom PHP Gadget Chain | Expert | __wakeup() → __get() → call_user_func() → exec() |
| 10 | [lab-10-phar-deserialization.md](lab-10-phar-deserialization.md) | PHAR Deserialization with Custom Gadget Chain | Expert | PHAR poliglota (JPG+PHAR) + SSTI Twig → RCE |

---

**Ferramentas:** ysoserial, PHPGGC, Burp Inspector  
**Magic bytes Java:** `ac ed` (hex) / `rO0AB` (Base64)  
**Formato PHP:** `O:N:"Classe":P:{propriedades}`
