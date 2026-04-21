# Lab 08 — Exploiting XXE via image file upload

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/xxe/lab-xxe-via-file-upload
**Categoria:** XXE

## Objetivo
Ler `/etc/hostname` fazendo upload de um arquivo SVG malicioso na seção de comentários da aplicação.

## Vulnerabilidade
A aplicação aceita upload de imagens SVG em comentários e as processa com uma biblioteca que faz parsing de XML (como Apache Batik). Como SVG é baseado em XML, o parser processa entidades externas definidas no DOCTYPE do SVG, executando XXE no contexto do servidor.

## Passos para resolver
1. Criar o arquivo `malicioso.svg` com o conteúdo do payload abaixo.
2. Navegar até qualquer post e adicionar um comentário com a imagem SVG como anexo.
3. Alterar o `Content-Type` da parte do arquivo para `image/svg+xml` no Burp, se necessário.
4. Submeter o comentário.
5. Visualizar a imagem gerada — o conteúdo de `/etc/hostname` aparece renderizado como texto no SVG.

## Payload
```xml
<?xml version="1.0" standalone="yes"?>
<!DOCTYPE ernw [ <!ENTITY xxe SYSTEM "file:///etc/hostname" > ]>
<svg width="128px" height="128px"
     xmlns="http://www.w3.org/2000/svg"
     xmlns:xlink="http://www.w3.org/1999/xlink"
     version="1.1">
  <text font-family="Verdana" font-size="16" x="10" y="40">&xxe;</text>
</svg>
```

## Por que funciona
SVG é um formato baseado em XML. Quando a biblioteca de processamento de imagens (ex.: Batik, ImageMagick com delegado XML) faz o parse do SVG para renderização, ela processa as entidades XML declaradas no DOCTYPE. A entidade `&xxe;` é expandida para o conteúdo de `/etc/hostname`, que é então renderizado como texto dentro do elemento `<text>` do SVG. A imagem resultante mostra o nome do host como texto visível.
