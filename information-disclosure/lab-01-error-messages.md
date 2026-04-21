# Lab 01 — Information Disclosure in Error Messages

**Nível:** Apprentice  
**URL:** https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages  
**Categoria:** Information Disclosure

## Objetivo
Obter o número de versão de um framework vulnerável exposto em mensagens de erro.

## Vulnerabilidade
A aplicação exibe mensagens de erro verbosas em produção. Ao fornecer um valor inválido para o parâmetro `productId`, o servidor lança uma exceção não tratada que revela detalhes do framework subjacente, incluindo nome e versão exata.

## Passos para resolver
1. Navegue pela aplicação e clique em um produto qualquer
2. Observe que a URL tem um parâmetro `productId` (ex: `?productId=1`)
3. Envie para o Repeater e modifique o `productId` para um valor não-numérico: `GET /product?productId=null`
4. A aplicação gera uma exceção e exibe mensagem de erro verbosa contendo: `Apache Struts 2 2.3.31`
5. Copie o número da versão e submeta para concluir o lab

## Payload
```
GET /product?productId=null HTTP/1.1
Host: LAB-ID.web-security-academy.net
```

Variações para disparar erros:
```
?productId=null
?productId=abc
?productId='
?productId=<script>
```

## Por que funciona
Mensagens de erro detalhadas (stack traces, exceções não tratadas) são projetadas para ambientes de desenvolvimento mas frequentemente permanecem habilitadas em produção por descuido de configuração. A versão do framework exposta pode ser pesquisada em bancos de CVEs para identificar vulnerabilidades conhecidas e exploráveis, aumentando significativamente o impacto do information disclosure. O Apache Struts 2.3.31, por exemplo, é afetado por vulnerabilidades críticas como o CVE que levou ao breach da Equifax.
