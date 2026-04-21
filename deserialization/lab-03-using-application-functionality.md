# Lab 03 — Using Application Functionality to Exploit Insecure Deserialization

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-using-application-functionality-to-exploit-insecure-deserialization  
**Categoria:** Insecure Deserialization

## Objetivo
Modificar o `avatar_link` no objeto serializado para deletar `/home/carlos/morale.txt` ao usar a funcionalidade de deleção de conta.

## Vulnerabilidade
Ao deletar a conta, o servidor desserializa o objeto de sessão e usa o atributo `avatar_link` para deletar o avatar do usuário no sistema de arquivos. Como o `avatar_link` não é validado, modificá-lo para apontar para um arquivo arbitrário faz o servidor deletar esse arquivo durante o processo de deleção de conta.

## Passos para resolver
1. Faça login com `wiener:peter` e crie uma segunda conta de backup
2. Acesse "My account" e localize a opção de upload de avatar e deleção de conta
3. Capture a requisição de deleção de conta no Repeater
4. Decodifique o cookie de sessão e identifique `avatar_link`
5. Modifique `avatar_link` para apontar para o arquivo alvo: `s:11:"avatar_link";s:23:"/home/carlos/morale.txt"`
6. Encode o payload e substitua o cookie
7. Altere a requisição para `POST /my-account/delete`
8. Envie — o servidor deleta a conta E o arquivo especificado no `avatar_link`

## Payload
```
O:4:"User":3:{s:8:"username";s:6:"wiener";s:12:"access_token";s:32:"ACCESS_TOKEN_AQUI";s:11:"avatar_link";s:23:"/home/carlos/morale.txt";}
```

## Por que funciona
A funcionalidade de deleção de conta é projetada para remover o arquivo de avatar do usuário. O caminho do avatar é lido do objeto de sessão desserializado sem validação. Ao substituir o caminho legítimo do avatar pelo caminho do arquivo alvo (`/home/carlos/morale.txt`), o servidor executa a operação de deleção de arquivo no alvo durante o processo normal de exclusão de conta. A funcionalidade legítima da aplicação é usada como vetor de ataque.
