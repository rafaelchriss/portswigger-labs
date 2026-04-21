# Lab 02 — Scanning Non-Standard Data Structures

**Nível:** Practitioner  
**URL:** https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-scanning-non-standard-data-structures  
**Categoria:** Essential Skills

## Objetivo

Identificar e explorar uma vulnerabilidade dentro de uma estrutura de dados não padrão em um cookie (campos separados por `:`), usando o recurso "Scan selected insertion point" do Burp Scanner para direcionar o teste ao ponto exato de injeção. O objetivo final é deletar o usuário `carlos`.

## Vulnerabilidade

O cookie de sessão contém múltiplos campos concatenados em formato não padrão (`usuario:token`). O Burp Scanner não reconhece automaticamente os pontos de injeção dentro de estruturas assim. A habilidade está em selecionar manualmente o segmento vulnerável para que o scanner teste injeções nele.

## Passos para resolver

1. Faça login com `wiener:peter`
2. Observe o cookie de sessão — ele contém algo como: `wiener:token123abc` (usuário + token separados por `:`)
3. No Burp Proxy, clique com botão direito na requisição → "Scan selected insertion point"
4. Selecione manualmente a parte do usuário no cookie (`wiener`)
5. O scanner testará injeções nesse ponto específico
6. Identifique a vulnerabilidade descoberta (XSS, SQLi ou command injection, dependendo do lab)
7. Explore manualmente usando o payload indicado pelo scanner
8. Execute o payload para deletar o usuário `carlos`

Como usar "Scan selected insertion point":

```
1. No Proxy → clique direito na requisição → "Send to Intruder"
2. Em Intruder → selecione o ponto de dados suspeito com o mouse
3. Clique direito → "Scan selected insertion point"
4. OU: clique direito no proxy → "Scan selected insertion point" diretamente
```

## Payload / Arquivo malicioso

Estrutura do cookie não padrão:

```
session=wiener:token123abc
              ^^^^^
              ponto de injeção selecionado manualmente
```

Estruturas não padrão comuns a identificar e decodificar antes de analisar:

```
user:token
base64(json)
field1|field2|field3
campo1=valor1&campo2=valor2  (dentro de cookie)
```

Exemplo de payload de command injection (se o scanner identificar esse vetor):

```
wiener;rm /home/carlos/morale.txt;
```

## Por que funciona

O Burp Scanner é treinado para reconhecer parâmetros em estruturas padrão (query strings, JSON, XML, formulários). Estruturas proprietárias — como cookies com delimitadores customizados — passam invisíveis para o scanner automático. Ao selecionar manualmente o ponto de inserção, o pentest força o scanner a tratar aquele segmento como um parâmetro testável, revelando vulnerabilidades que varreduras automáticas completas ignorariam. É uma técnica de amplificação de cobertura com mínimo esforço adicional.
