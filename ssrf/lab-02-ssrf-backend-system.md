# Lab 02 — Basic SSRF against another back-end system

**Nível:** Apprentice
**URL:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system
**Categoria:** SSRF

## Objetivo
Descobrir qual IP no range `192.168.0.0/24` tem um painel admin na porta 8080 e deletar o usuário `carlos`.

## Vulnerabilidade
O parâmetro `stockApi` faz o servidor realizar requisições HTTP. A rede interna contém um serviço administrativo em uma porta não-padrão, inacessível externamente. O atacante usa a aplicação como scanner de rede interno.

## Passos para resolver
1. Interceptar `POST /product/stock` com o Burp Suite.
2. Enviar a requisição para o Burp Intruder.
3. Marcar a posição de ataque no último octeto do IP (substituir o número por `§1§`).
4. Usar payload de lista numérica de 1 a 255.
5. Identificar a resposta com status 200 e conteúdo de painel admin.
6. Usar o IP correto para deletar `carlos`.

## Payload

**Payload no Intruder (posição marcada com §):**
```
stockApi=http://192.168.0.§1§:8080/admin
```

**Deletar o usuário (substituir pelo IP encontrado):**
```
stockApi=http://192.168.0.182:8080/admin/delete?username=carlos
```

## Por que funciona
O servidor da aplicação tem acesso à rede interna `192.168.0.0/24`, enquanto o atacante não tem. Ao varrer os 255 possíveis IPs com o Intruder, o servidor faz as requisições de dentro da rede interna. Quando o IP correto é encontrado (resposta 200 com conteúdo de admin), o atacante usa o mesmo vetor para executar a ação administrativa — aproveitando que o serviço interno não tem autenticação para requisições da rede interna.
