# Lab 13 — Insecure Direct Object References (IDOR)

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references  
**Categoria:** Access Control

## Objetivo
Baixar a transcrição de outro usuário que contenha suas credenciais e usá-las para fazer login.

## Vulnerabilidade
O sistema de chat ao vivo salva transcrições como arquivos numerados sequencialmente no servidor. Um usuário pode baixar transcrições de outros usuários simplesmente alterando o número do arquivo na URL. Arquivos são nomeados sequencialmente sem qualquer token de acesso ou verificação de autorização.

## Credenciais
Nenhuma inicial — as credenciais são obtidas durante o ataque.

## Passos para resolver
1. Acesse a funcionalidade de "Live chat" no laboratório.
2. Envie algumas mensagens e clique em "View transcript" para baixar sua transcrição.
3. Observe a URL de download — ela aponta para um arquivo numerado: `GET /download-transcript/2.txt`.
4. O arquivo `2.txt` é a sua transcrição. O arquivo `1.txt` pertence a outro usuário.
5. Modifique o número na URL para `1`.
6. O arquivo será baixado contendo a transcrição de chat de outro usuário, que inclui suas credenciais.
7. Use as credenciais encontradas para fazer login como `carlos`.
8. O lab será resolvido ao fazer login com sucesso.

## Requisições HTTP chave
```http
GET /download-transcript/2.txt HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[seu-cookie]
```

Modificado para acessar transcrição de outro usuário:
```http
GET /download-transcript/1.txt HTTP/1.1
Host: seu-lab.web-security-academy.net
Cookie: session=[seu-cookie]
```

Conteúdo da transcrição vazada:
```
carlos: minha senha é senha123
```

## Por que funciona
Os arquivos de transcrição são armazenados com nomes sequenciais simples (`1.txt`, `2.txt`, etc.) sem nenhum componente aleatório ou token de acesso. O servidor não verifica se o usuário que solicita o arquivo é o mesmo usuário ao qual o arquivo pertence. Qualquer usuário autenticado pode iterar os números (1, 2, 3...) para baixar transcrições de outros usuários. O servidor deveria associar cada arquivo a um usuário e verificar a autorização antes de servir o conteúdo.
