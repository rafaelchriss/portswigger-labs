# Lab 05 — Server-side template injection with information disclosure via user-supplied objects

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-information-disclosure-via-user-supplied-objects
**Categoria:** SSTI

## Objetivo
Identificar o engine como Django (Python) e vazar a `SECRET_KEY` da aplicação usando o objeto `settings` disponível no contexto de template.

## Vulnerabilidade
A aplicação usa Django com `DEBUG=True`, o que expõe o objeto `settings` no contexto dos templates. Ao injetar expressões no template, o atacante pode acessar qualquer atributo de `settings`, incluindo a `SECRET_KEY` — usada para assinar cookies de sessão e tokens CSRF.

## Passos para resolver
1. Testar `{{7*7}}` para confirmar que é Jinja2-like.
2. Usar `{% debug %}` para listar todos os objetos disponíveis no contexto.
3. Identificar `settings` na lista.
4. Extrair a `SECRET_KEY` diretamente.

## Payload

**Detecção:**
```
{{7*7}}
```

**Exploração — listar objetos disponíveis:**
```
{% debug %}
```
Retorna dicionário com todos os objetos e variáveis disponíveis no contexto.

**Extrair a chave secreta:**
```
{{settings.SECRET_KEY}}
```

## Por que funciona
O objeto `settings` do Django é a instância de configuração da aplicação — contém todas as variáveis definidas em `settings.py`, incluindo `SECRET_KEY`. Com `DEBUG=True`, esse objeto é injetado automaticamente no contexto de todos os templates. A `SECRET_KEY` é usada pelo Django para assinar criptograficamente cookies de sessão, tokens CSRF, e URLs com validade temporal. Com posse dessa chave, um atacante pode forjar sessões arbitrárias, escalar privilégios e assumir qualquer conta — incluindo a de administrador.
