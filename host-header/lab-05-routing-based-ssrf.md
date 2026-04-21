# Lab 05 — Routing-based SSRF

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/host-header/exploiting/lab-host-header-routing-based-ssrf  
**Categoria:** Host Header

## Objetivo
Explorar o roteamento baseado no Host header para forçar o servidor a acessar o painel admin interno na faixa `192.168.0.0/24` e deletar carlos.

## Vulnerabilidade
O servidor ou balanceador de carga usa o header `Host` para rotear requisições para backends internos sem validar se o host especificado é legítimo. Ao especificar IPs internos no `Host`, o servidor faz requisições para backends que deveriam ser inacessíveis externamente — um ataque de SSRF (Server-Side Request Forgery) baseado em roteamento.

## Passos para resolver
1. Envie `GET /` para o Repeater
2. Substitua o Host por Burp Collaborator para confirmar o comportamento de roteamento
3. Verifique interações no Burp Collaborator — confirme que o servidor emite requisições DNS/HTTP para o domínio especificado
4. Envie para o Intruder e configure varredura da faixa interna:
   - Desmarque "Update Host header to match target"
   - Configure: `Host: 192.168.0.§1§`
   - Payload: Numbers, 0-255, step 1
5. Inicie o ataque — identifique IP que retorna `302` para `/admin`
6. No Repeater, acesse com o IP descoberto: `GET /admin HTTP/1.1` com `Host: 192.168.0.X`
7. Identifique o token CSRF no formulário de admin
8. Delete carlos via POST

## Payload
Varredura via Intruder:
```http
GET / HTTP/1.1
Host: 192.168.0.§0§

```

Após descobrir o IP:
```http
POST /admin/delete HTTP/1.1
Host: 192.168.0.X
Cookie: session=COOKIE_DE_SESSAO

csrf=TOKEN_CSRF&username=carlos
```

## Por que funciona
A infraestrutura usa o header `Host` para decidir para qual backend rotear a requisição. Sem validação de whitelist, qualquer valor no `Host` é aceito e o servidor tenta rotear para o endereço especificado. IPs na faixa `192.168.0.0/24` são endereços internos da rede do servidor. Ao varrer essa faixa via Intruder, o atacante identifica qual IP hospeda o painel admin interno. O servidor faz a requisição internamente com suas próprias credenciais de rede, contornando qualquer firewall externo que bloquearia acesso direto ao IP interno.
