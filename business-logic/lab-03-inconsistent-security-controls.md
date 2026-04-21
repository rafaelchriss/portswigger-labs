# Lab 03 — Inconsistent Security Controls

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-security-controls  
**Categoria:** Business Logic

## Objetivo
Registrar uma conta, atualizar o email para um endereço `@dontwannacry.com` e acessar o painel administrativo restrito a funcionários, depois deletar `carlos`.

## Vulnerabilidade
A aplicação tem uma funcionalidade exclusiva para usuários com email de domínio corporativo (`@dontwannacry.com`). Porém, qualquer usuário pode atualizar seu email após o registro, incluindo para esse domínio corporativo, sem que a aplicação verifique se o email realmente pertence ao usuário. A verificação de "funcionário" é feita pelo domínio do email, mas a troca de email não requer verificação do novo endereço.

## Credenciais
Nenhuma inicial — cria-se uma conta durante o ataque.

## Passos para resolver
1. Acesse a página de registro da aplicação.
2. Registre uma nova conta usando o servidor de email do laboratório (fornecido na interface do lab). Use um email como: `qualquercoisa@exploit-server-id.exploit-server.net`.
3. Confirme o email de ativação enviado para o servidor de email do lab.
4. Faça login com a nova conta.
5. Acesse a página "My Account" e localize o campo de atualização de email.
6. Atualize o email para: `qualquercoisa@dontwannacry.com`.
7. Salve a alteração — a aplicação não envia email de confirmação para o novo endereço e aceita diretamente.
8. Acesse `/admin` — como seu email agora é do domínio `@dontwannacry.com`, o acesso é liberado.
9. Delete o usuário `carlos`.

## Requisições HTTP chave
Atualização de email sem confirmação:
```http
POST /my-account/change-email HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[seu-cookie]
Content-Type: application/x-www-form-urlencoded

email=qualquercoisa%40dontwannacry.com
```

## Por que funciona
A aplicação implementa dois processos com níveis de segurança inconsistentes:
1. **Registro**: requer verificação de email (link enviado para o endereço).
2. **Atualização de email**: aceita qualquer novo endereço sem verificação.

Isso cria uma brecha: o registro verifica que você controla o email original, mas a atualização não verifica o novo email. Um atacante pode registrar com um email legítimo e depois atualizar para qualquer domínio corporativo sem prova de propriedade do novo endereço.
