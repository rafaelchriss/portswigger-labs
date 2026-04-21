# Lab 12 — Password Brute-Force via Password Change

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change
**Categoria:** Authentication

## Objetivo
Explorar diferenças nas mensagens de erro da funcionalidade de troca de senha para crackear a senha atual de Carlos sem disparar proteções tradicionais de brute force.

## Vulnerabilidade
A funcionalidade de mudança de senha revela diferentes mensagens dependendo do estado da validação, permitindo inferir se a senha atual está correta:

```
senha_atual incorreta + novas_diferentes  → "Current password is incorrect"
senha_atual correta   + novas_diferentes  → "New passwords do not match"
```

Essa discrepância cria um oráculo de senha que não ativa proteções de bloqueio de conta no endpoint `/login`.

## Credenciais
- Conta própria: `wiener:peter`
- Vítima: `carlos`
- Wordlist: `auth-lab-passwords`

## Passos para resolver
1. Fazer login com `wiener:peter` e analisar o formulário de mudança de senha
2. Capturar `POST /my-account/change-password` e enviar ao Intruder
3. Alterar `username=carlos` no corpo da requisição
4. Posicionar payload em `current-password=§candidate§`
5. Definir `new-password-1=abc` e `new-password-2=xyz` (intencionalmente diferentes)
6. Configurar Grep-Match para detectar "New passwords do not match"
7. Executar com lista de senhas candidatas — resposta contendo a mensagem alvo indica senha atual correta
8. Fazer login como Carlos com a senha descoberta

## Payload / Exploit
```http
POST /my-account/change-password HTTP/1.1

username=carlos&current-password=§candidate§&new-password-1=abc&new-password-2=xyz
```

## Por que funciona
A lógica de validação da troca de senha verifica a senha atual primeiro. Se incorreta, retorna "Current password is incorrect" imediatamente. Se correta, avança para verificar se as novas senhas coincidem — como foram propositalmente diferentes (`abc` vs `xyz`), retorna "New passwords do not match". A mensagem diferente age como um oráculo binário: "não coincide" = senha atual está certa. O ataque acontece no endpoint de troca de senha (não no login), evitando proteções de brute force que normalmente monitoram apenas `/login`.
