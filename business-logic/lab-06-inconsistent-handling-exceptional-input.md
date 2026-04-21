# Lab 06 — Inconsistent Handling of Exceptional Input

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input  
**Categoria:** Business Logic

## Objetivo
Registrar uma conta com um email crafatado para que, após o truncamento pelo servidor, o domínio efetivo seja `@dontwannacry.com`, e acessar o painel admin para deletar `carlos`.

## Vulnerabilidade
A aplicação trunca endereços de email muito longos para um número máximo de caracteres (255). Ao criar um email longo com o domínio corporativo (`@dontwannacry.com`) posicionado de forma que caia exatamente dentro do limite após o truncamento, é possível "enganar" a validação de domínio. O sistema valida o domínio do email, mas não considera que o próprio processo de truncamento pode criar um domínio diferente do original.

## Credenciais
Nenhuma inicial — cria-se uma conta durante o ataque.

## Passos para resolver
1. Acesse a página de registro.
2. Use o servidor de email do laboratório para receber o email de confirmação.
3. Monte um email estrategicamente longo:
   - `@dontwannacry.com` tem 17 caracteres
   - O limite é 255 caracteres
   - Fórmula: comprimento do padding = 255 - 17 = 238 caracteres `a` antes do `@`
   - Então: 238 `a` + `@dontwannacry.com` = 255 caracteres → após truncar, email é `aaa...a@dontwannacry.com`
   - O email completo (antes do truncamento) inclui o domínio do exploit server depois: `aaa...a@dontwannacry.com.exploit-[id].exploit-server.net`
4. Registre a conta com esse email. O email de confirmação será enviado para o exploit server (já que o endereço real inclui o domínio do exploit server após o truncamento dos 255 chars remove apenas a parte depois de `@dontwannacry.com`).
5. Confirme o email e faça login.
6. A aplicação verifica o domínio do email cadastrado e vê `@dontwannacry.com` — libera acesso ao painel admin.
7. Acesse `/admin` e delete `carlos`.

## Requisições HTTP chave
Email crafatado para registro (exemplo com 238 'a'):
```
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa@dontwannacry.com.exploit-0ab1.exploit-server.net
```

Após o servidor truncar para 255 caracteres, o email armazenado fica:
```
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa@dontwannacry.com
```

```http
POST /register HTTP/1.1
Host: seu-lab.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=attacker&email=[email-crafatado]&password=senha123
```

## Por que funciona
O servidor trunca emails longos para evitar problemas de armazenamento, mas aplica o truncamento após receber o email completo. O email de confirmação é enviado para o endereço completo (incluindo o domínio do exploit server no final), então a confirmação chega ao atacante. Após o truncamento e armazenamento, o domínio visível ao sistema de verificação de funcionários é `@dontwannacry.com`. Validar o email completo antes e depois do truncamento, ou rejeitar emails acima do limite, seria a solução correta.
