# Lab 01 — Modifying Serialized Objects

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-objects  
**Categoria:** Insecure Deserialization

## Objetivo
Modificar o cookie de sessão serializado para obter privilégios administrativos e deletar o usuário carlos.

## Vulnerabilidade
O cookie de sessão contém um objeto PHP serializado que inclui o atributo `admin` como booleano. O servidor desserializa o cookie sem verificação de integridade, confiando cegamente nos dados fornecidos pelo usuário. Modificar `b:0` para `b:1` concede privilégios administrativos.

## Passos para resolver
1. Faça login com `wiener:peter`
2. Capture a requisição `GET /my-account` no Burp Proxy
3. Localize o cookie de sessão — é URL-encoded + Base64
4. No Repeater, use o painel Inspector do Burp para decodificar o cookie
5. Observe o objeto PHP serializado: `O:4:"User":2:{s:8:"username";s:6:"wiener";s:5:"admin";b:0;}`
6. Altere `b:0` para `b:1` no atributo `admin`
7. Re-encode e substitua o cookie
8. Reenvie a requisição — a resposta deve conter link para `/admin`
9. Acesse `/admin/delete?username=carlos`

## Payload
```
O:4:"User":2:{s:8:"username";s:6:"wiener";s:5:"admin";b:1;}
```

Codificação para Base64:
```bash
echo -n 'O:4:"User":2:{s:8:"username";s:6:"wiener";s:5:"admin";b:1;}' | base64
```

## Por que funciona
O objeto PHP serializado usa o formato `b:0` (booleano false) e `b:1` (booleano true) para representar valores. O servidor desserializa o cookie e usa diretamente o valor do atributo `admin` para verificar se o usuário tem acesso administrativo. Como não há assinatura ou MAC verificando a integridade do cookie, qualquer alteração é aceita pelo servidor. Mudar `b:0` para `b:1` eleva o usuário wiener a administrador.
