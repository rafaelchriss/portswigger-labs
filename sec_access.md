# Controle de Acesso e Lógica de Negócio — PortSwigger Web Security Academy
## Guia Completo de Labs com Writeups Detalhados

---

# PARTE 1 — ACCESS CONTROL (Controle de Acesso)

## Conceitos Fundamentais

**Controle de acesso** é a aplicação de restrições sobre quem está autorizado a realizar ações ou acessar recursos em uma aplicação. Ele depende de três pilares:

- **Autenticação**: confirma que o usuário é quem diz ser
- **Gerenciamento de sessão**: identifica qual usuário está fazendo cada requisição HTTP subsequente
- **Controle de acesso**: determina se o usuário autenticado tem permissão para realizar a ação solicitada

### Tipos de Controle de Acesso

**Controle Vertical (Vertical Access Control)**
Restringe funcionalidades sensíveis a tipos específicos de usuários. Ex: administradores podem deletar contas; usuários comuns, não.

**Controle Horizontal (Horizontal Access Control)**
Restringe o acesso a recursos do mesmo tipo entre usuários de mesmo nível. Ex: cada cliente bancário vê apenas suas próprias transações.

**Controle Dependente de Contexto (Context-Dependent)**
Previne ações fora da sequência esperada. Ex: impedir alteração no carrinho após o pagamento ter sido processado.

### Vetores de Ataque em Controle de Acesso

- **Funcionalidade desprotegida**: URLs administrativas acessíveis sem autenticação real
- **Controle por parâmetro**: privilégios armazenados em cookies ou parâmetros manipuláveis pelo usuário
- **Headers não-padrão**: uso de `X-Original-URL` ou `X-Rewrite-URL` para contornar restrições de plataforma
- **Troca de método HTTP**: uma ação bloqueada via POST pode ser permitida via GET ou POSTX
- **Processos multi-etapa sem controle em todas as etapas**: acesso não verificado em etapas intermediárias
- **Controle baseado em Referer**: confiança no header HTTP `Referer` para autorizar ações
- **IDOR (Insecure Direct Object References)**: uso de entrada do usuário para acessar objetos diretamente sem validação de autorização

---

## IDOR — Insecure Direct Object References

IDOR é uma subcategoria de vulnerabilidade de controle de acesso que ocorre quando uma aplicação usa entrada fornecida pelo usuário para acessar objetos de banco de dados ou arquivos diretamente, sem verificar se o usuário tem permissão para acessá-los.

### Exemplos Clássicos de IDOR

**Referência a objeto de banco de dados:**
```
https://insecure-website.com/customer_account?customer_number=132355
```
Modificar `customer_number` para `132356` expõe dados de outro cliente.

**Referência a arquivo estático:**
```
https://insecure-website.com/static/12144.txt
```
Modificar o número do arquivo pode revelar transcrições ou dados de outros usuários.

---

# LABS DE ACCESS CONTROL (13 Labs)

---

## Lab 1 — Unprotected Admin Functionality
**Nível:** Apprentice

### Conceito
O painel administrativo está exposto publicamente sem qualquer proteção de autenticação. A URL pode ser descoberta via `robots.txt`.

### Objetivo
Acessar o painel administrativo e deletar o usuário `carlos`.

### Passos Detalhados

1. Acesse o laboratório e navegue até o arquivo `robots.txt`:
   ```
   GET /robots.txt
   ```
2. Observe a entrada `Disallow` que revela o caminho do painel admin. Exemplo típico:
   ```
   User-agent: *
   Disallow: /administrator-panel
   ```
3. Navegue diretamente para a URL revelada:
   ```
   GET /administrator-panel
   ```
4. No painel administrativo, localize a opção para deletar usuários.
5. Clique em "Delete" ao lado do usuário `carlos`.

### O que foi explorado
A aplicação confia que o `robots.txt` manterá a URL secreta dos usuários maliciosos, mas isso é segurança por obscuridade — qualquer pessoa pode ler o `robots.txt`.

---

## Lab 2 — Unprotected Admin Functionality with Unpredictable URL
**Nível:** Apprentice

### Conceito
O painel administrativo está em uma URL "imprevisível" (com sufixo aleatório), mas essa URL é exposta no código-fonte JavaScript da página principal.

### Objetivo
Descobrir a URL do painel admin via código-fonte e deletar `carlos`.

### Passos Detalhados

1. Acesse a página inicial do laboratório.
2. Abra as ferramentas de desenvolvedor do navegador (F12) ou use o Burp Suite para ver a resposta do servidor.
3. Inspecione o código-fonte da página. Procure por scripts JavaScript que referenciem rotas administrativas. Você encontrará algo como:
   ```javascript
   var isAdmin = false;
   if (isAdmin) {
       var adminPanelTag = document.createElement('a');
       adminPanelTag.setAttribute('href', '/admin-a8k3p2');
       adminPanelTag.innerText = 'Admin panel';
       document.getElementById('adminPanelTag').appendChild(adminPanelTag);
   }
   ```
4. Copie o caminho encontrado (ex: `/admin-a8k3p2`) — o sufixo é diferente em cada instância do lab.
5. Navegue para essa URL diretamente no navegador:
   ```
   GET /admin-a8k3p2
   ```
6. Acesse o painel e delete o usuário `carlos`.

### O que foi explorado
Desenvolvedores às vezes expõem URLs "secretas" no JavaScript client-side, tornando a "segurança por obscuridade" completamente ineficaz — o código enviado ao navegador é sempre legível pelo usuário.

---

## Lab 3 — User Role Controlled by Request Parameter
**Nível:** Apprentice

### Conceito
A aplicação determina o papel (role) do usuário com base em um cookie que pode ser manipulado pelo próprio usuário.

### Objetivo
Fazer login como `wiener` e manipular o cookie para obter acesso de administrador e deletar `carlos`.

### Credenciais
- Usuário: `wiener`
- Senha: `peter`

### Passos Detalhados

1. Abra o Burp Suite e configure o navegador para usar o proxy.
2. Faça login com as credenciais `wiener:peter`.
3. Observe os cookies definidos após o login. Você verá algo como:
   ```
   Cookie: session=abc123; Admin=false
   ```
4. Tente acessar `/admin` — você receberá uma resposta de acesso negado.
5. Intercepte qualquer requisição com o Burp Suite (Proxy > Intercept).
6. Modifique o cookie `Admin` de `false` para `true`:
   ```
   Cookie: session=abc123; Admin=true
   ```
7. Envie a requisição modificada.
8. Agora acesse `/admin` com o cookie alterado — o acesso será concedido.
9. Delete o usuário `carlos` pelo painel administrativo.

### O que foi explorado
Nunca armazene informações de privilégio em cookies ou parâmetros controlados pelo usuário sem assinatura criptográfica. Um cookie `Admin=true` pode ser trivialmente falsificado.

---

## Lab 4 — User Role Can Be Modified in User Profile
**Nível:** Apprentice

### Conceito
A API de atualização de perfil retorna um objeto JSON com o papel do usuário, e aceita parâmetros extras na requisição, permitindo que o usuário injete um `roleid` arbitrário.

### Objetivo
Modificar o `roleid` na resposta/requisição do perfil para obter acesso de administrador e deletar `carlos`.

### Credenciais
- Usuário: `wiener`
- Senha: `peter`

### Passos Detalhados

1. Faça login com `wiener:peter`.
2. Navegue para a página "My Account" e observe o formulário de atualização de email.
3. Insira um email válido qualquer e clique em "Update email".
4. Intercepte essa requisição POST no Burp Suite. O corpo será algo como:
   ```
   POST /my-account/change-email
   {"email":"test@test.com"}
   ```
5. Observe a resposta do servidor — ela retorna um JSON com informações do usuário, incluindo o `roleid`:
   ```json
   {"username":"wiener","email":"test@test.com","roleid":1}
   ```
6. Envie a requisição ao Burp Repeater.
7. Modifique o corpo da requisição para incluir o parâmetro `roleid` com valor `2` (admin):
   ```json
   {"email":"test@test.com","roleid":2}
   ```
8. Envie a requisição modificada. A resposta confirmará que o `roleid` agora é `2`.
9. Navegue para `/admin` — o acesso será concedido.
10. Delete o usuário `carlos`.

### O que foi explorado
A API aceita parâmetros adicionais sem validação, chamado de "mass assignment" ou "auto-binding". O servidor não deveria aceitar `roleid` como campo editável pelo usuário.

---

## Lab 5 — URL-Based Access Control Can Be Circumvented
**Nível:** Apprentice

### Conceito
A aplicação usa um firewall de front-end que bloqueia acesso externo a `/admin`, mas o framework back-end suporta o header `X-Original-URL` para reescrever a URL da requisição, contornando o bloqueio.

### Objetivo
Contornar o bloqueio do front-end usando o header `X-Original-URL` e deletar `carlos`.

### Passos Detalhados

1. Tente acessar `/admin` diretamente — você receberá uma resposta `403 Forbidden`.
2. No Burp Suite, intercepte a requisição e envie ao Repeater.
3. Modifique a requisição para usar o header `X-Original-URL`:
   ```
   GET / HTTP/1.1
   Host: seu-lab.web-security-academy.net
   X-Original-URL: /admin
   ```
4. Envie a requisição — o painel admin será exibido.
5. Para deletar `carlos`, você precisa passar os parâmetros na query string da URL principal (já que o caminho real vai no header). Monte assim:
   ```
   GET /?username=carlos HTTP/1.1
   Host: seu-lab.web-security-academy.net
   X-Original-URL: /admin/delete
   ```
6. Envie a requisição — `carlos` será deletado e o lab será resolvido.

### O que foi explorado
Frameworks como Spring suportam headers não-padrão para reescrita de URL internamente. Se o front-end faz controle de acesso apenas pela URL visível, mas o back-end usa o header, o controle é completamente contornado.

---

## Lab 6 — Method-Based Access Control Can Be Circumvented
**Nível:** Apprentice

### Conceito
A aplicação implementa controles de acesso baseados no método HTTP, bloqueando POST mas não verificando adequadamente outros métodos como GET ou POSTX para a mesma ação administrativa.

### Objetivo
Como usuário `wiener`, contornar o controle de acesso baseado em método para escalar privilégios e deletar `carlos`.

### Credenciais
- Admin: `administrator:admin`
- Usuário: `wiener:peter`

### Passos Detalhados

1. Faça login como `administrator:admin` e acesse o painel admin.
2. Promova ou rebaixe um usuário qualquer e intercepte a requisição no Burp Suite. Anote o formato:
   ```
   POST /admin-roles
   username=carlos&action=upgrade
   ```
3. Faça logout e entre como `wiener:peter`. Copie o cookie de sessão de `wiener`.
4. No Burp Repeater, use a requisição de admin capturada anteriormente, mas troque o cookie pelo de `wiener`.
5. Envie a requisição POST — você receberá `401 Unauthorized`.
6. Troque o método de `POST` para `GET` e mova os parâmetros para a query string:
   ```
   GET /admin-roles?username=wiener&action=upgrade HTTP/1.1
   Cookie: session=[cookie-do-wiener]
   ```
7. Envie — o servidor pode processar a requisição sem verificar o método.
8. Se ainda bloqueado, tente converter para `POSTX` (método não-padrão):
   Clique com botão direito no Repeater > "Change request method" no Burp para tentar variações.
9. Verifique que `wiener` agora tem status de administrador.

### O que foi explorado
Controles de acesso que verificam apenas o método HTTP são insuficientes. A mesma ação deve ser protegida independentemente do método HTTP utilizado.

---

## Lab 7 — Multi-Step Process with No Access Control on One Step
**Nível:** Practitioner

### Conceito
O processo de elevação de privilégios tem múltiplas etapas. O controle de acesso está implementado na primeira etapa, mas a etapa de confirmação (`confirmed=true`) não verifica a autorização, permitindo que qualquer usuário pule diretamente para ela.

### Objetivo
Como `wiener`, pular a etapa protegida e enviar diretamente a confirmação para se tornar administrador e deletar `carlos`.

### Credenciais
- Admin: `administrator:admin`
- Usuário: `wiener:peter`

### Passos Detalhados

1. Faça login como `administrator:admin` e acesse o painel admin.
2. Tente promover um usuário e intercepte as requisições no Burp Suite. Observe duas requisições:
   - **Etapa 1** (formulário de upgrade):
     ```
     POST /admin-roles
     username=carlos&action=upgrade
     ```
     Retorna uma página de confirmação.
   - **Etapa 2** (confirmação):
     ```
     POST /admin-roles
     action=upgrade&username=carlos&confirmed=true
     ```
3. Anote o formato da etapa 2 (com `confirmed=true`).
4. Faça logout e entre como `wiener:peter`. Copie o cookie de sessão.
5. No Burp Repeater, monte a requisição da **etapa 2** com o cookie de `wiener` e `username=wiener`:
   ```
   POST /admin-roles HTTP/1.1
   Host: seu-lab.web-security-academy.net
   Cookie: session=[cookie-do-wiener]
   Content-Type: application/x-www-form-urlencoded
   
   action=upgrade&confirmed=true&username=wiener
   ```
6. Envie — a requisição será aceita sem verificar autorização.
7. Acesse `/admin` — agora você terá acesso.
8. Delete `carlos`.

### O que foi explorado
A etapa de confirmação é frequentemente esquecida pelos desenvolvedores ao implementar controles de acesso. Toda etapa de um processo multi-etapa deve ser protegida individualmente.

---

## Lab 8 — Referer-Based Access Control
**Nível:** Practitioner

### Conceito
A aplicação controla o acesso ao endpoint `/admin-roles` verificando o header `Referer` da requisição. Se o `Referer` aponta para `/admin`, o acesso é permitido — sem verificar se o usuário é realmente administrador.

### Objetivo
Como `wiener`, adicionar um header `Referer` forjado para se elevar a administrador e deletar `carlos`.

### Credenciais
- Admin: `administrator:admin`
- Usuário: `wiener:peter`

### Passos Detalhados

1. Faça login como `administrator:admin` e promova/rebaixe um usuário pelo painel admin.
2. Intercepte a requisição no Burp Suite. Observe que ela inclui:
   ```
   GET /admin-roles?username=carlos&action=upgrade HTTP/1.1
   Referer: https://seu-lab.web-security-academy.net/admin
   ```
3. Note que o método é GET com parâmetros na query string.
4. Faça logout e entre como `wiener:peter`. Copie o cookie de sessão.
5. No Burp Repeater, monte a seguinte requisição com o cookie de `wiener`:
   ```
   GET /admin-roles?username=wiener&action=upgrade HTTP/1.1
   Host: seu-lab.web-security-academy.net
   Cookie: session=[cookie-do-wiener]
   Referer: https://seu-lab.web-security-academy.net/admin
   ```
6. Envie — o servidor verifica apenas o header `Referer` e aceita a requisição.
7. Acesse `/admin` para confirmar que `wiener` agora é administrador.
8. Delete `carlos`.

### O que foi explorado
O header `Referer` é controlado pelo cliente e pode ser forjado facilmente. Nunca use-o como mecanismo de controle de acesso.

---

## Lab 9 — User ID Controlled by Request Parameter
**Nível:** Apprentice

### Conceito
O endpoint da conta do usuário usa o parâmetro `id` (com o nome do usuário) para determinar qual conta exibir. Não há verificação se o usuário logado corresponde ao `id` solicitado.

### Objetivo
Como `wiener`, acessar a conta de `carlos` e obter sua API key.

### Credenciais
- Usuário: `wiener:peter`

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Observe que a URL da página "My Account" é:
   ```
   GET /my-account?id=wiener
   ```
3. No Burp Suite (ou diretamente no navegador), modifique o parâmetro `id` para `carlos`:
   ```
   GET /my-account?id=carlos
   ```
4. A página exibirá a conta de `carlos`, incluindo sua API key.
5. Copie a API key e submeta como resposta do lab.

### O que foi explorado
Escalação horizontal clássica via IDOR. O servidor não verifica se o usuário da sessão tem permissão para acessar o recurso do `id` solicitado.

---

## Lab 10 — User ID Controlled by Request Parameter, with Unpredictable User IDs
**Nível:** Apprentice

### Conceito
Similar ao lab anterior, mas os usuários são identificados por GUIDs (strings longas aleatórias) em vez de nomes. Porém, os GUIDs são expostos nos posts de blog da aplicação.

### Objetivo
Encontrar o GUID de `carlos` nos posts do blog e usá-lo para acessar a conta e obter a API key.

### Credenciais
- Usuário: `wiener:peter`

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Observe que a URL da página "My Account" usa um GUID:
   ```
   GET /my-account?id=f2c1a8b3-4d5e-6f7a-8b9c-0d1e2f3a4b5c
   ```
3. Navegue pelos posts do blog na página inicial. Procure por posts escritos por `carlos`.
4. Clique no nome do autor `carlos` em qualquer post ou observe o HTML da página — o link para o perfil de `carlos` contém o GUID dele:
   ```html
   <a href="/blogs?userId=e3b0c44298fc1c149afb">carlos</a>
   ```
   Ou inspecione a URL ao passar o mouse sobre o nome do autor.
5. Copie o GUID de `carlos`.
6. Acesse a conta de `carlos` usando o GUID encontrado:
   ```
   GET /my-account?id=[GUID-do-carlos]
   ```
7. A API key de `carlos` será exibida — submeta-a como resposta.

### O que foi explorado
GUIDs não são segurança. Se eles são expostos em qualquer parte da aplicação (posts públicos, comentários, URLs), a "imprevisibilidade" é eliminada e o IDOR continua explorável.

---

## Lab 11 — User ID Controlled by Request Parameter with Data Leakage in Redirect
**Nível:** Apprentice

### Conceito
Quando um usuário não autorizado tenta acessar a página de outro usuário, a aplicação redireciona para outra página. Porém, **o corpo da resposta de redirecionamento (302)** ainda contém os dados sensíveis do usuário alvo antes de redirecionar.

### Objetivo
Interceptar a resposta de redirecionamento antes que o navegador siga o redirect e extrair a API key de `carlos`.

### Credenciais
- Usuário: `wiener:peter`

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Tente acessar a conta de `carlos`:
   ```
   GET /my-account?id=carlos
   ```
3. O servidor responde com `302 Found`, redirecionando para a página de login ou inicial.
4. Normalmente o navegador seguiria o redirect automaticamente. Para ver a resposta antes do redirect, use o Burp Suite:
   - Abra Proxy > Intercept > "Intercept server responses"
   - Ou no Burp Repeater, envie a requisição e observe a resposta completa.
5. Na resposta `302`, examine o corpo da resposta HTTP — ele contém o HTML da página da conta de `carlos`, incluindo a API key:
   ```html
   Your API Key is: AbCdEf123456XyZ...
   ```
6. Copie a API key e submeta.

### O que foi explorado
Mesmo que a aplicação redirecione usuários não autorizados, se o conteúdo sensível é renderizado antes do redirect no corpo da resposta HTTP, ele pode ser lido por qualquer ferramenta que intercepte o tráfego antes do navegador seguir o redirecionamento.

---

## Lab 12 — User ID Controlled by Request Parameter with Password Disclosure
**Nível:** Apprentice

### Conceito
A página de perfil do usuário exibe a senha atual preenchida em um campo de senha (com `type="password"`). Ao acessar o perfil de outro usuário via IDOR, a senha é exposta no HTML — apenas mascarada visualmente, mas presente no código-fonte.

### Objetivo
Acessar o perfil do `administrator` via IDOR, extrair a senha do código-fonte e usá-la para fazer login e deletar `carlos`.

### Credenciais
- Usuário: `wiener:peter`

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Acesse a página "My Account" e observe a URL:
   ```
   GET /my-account?id=wiener
   ```
3. Modifique o parâmetro `id` para `administrator`:
   ```
   GET /my-account?id=administrator
   ```
4. A página da conta do `administrator` será exibida, com um campo de senha preenchido (visualmente mascarado com `***`).
5. Inspecione o código-fonte da página (Ctrl+U ou via Burp) e procure pelo campo de senha:
   ```html
   <input type="password" name="password" value="s3cur3p4ss!" />
   ```
6. Copie o valor do atributo `value` — essa é a senha do administrador.
7. Faça logout e faça login como `administrator` com a senha encontrada.
8. Acesse o painel admin e delete `carlos`.

### O que foi explorado
Senhas nunca devem ser pré-preenchidas em campos de formulário HTML. Mesmo com `type="password"`, o valor está no DOM e pode ser lido por qualquer um com acesso ao código-fonte.

---

## Lab 13 — Insecure Direct Object References (IDOR)
**Nível:** Apprentice

### Conceito
O sistema de chat ao vivo salva transcrições como arquivos numerados sequencialmente no servidor. Um usuário pode baixar transcrições de outros usuários simplesmente alterando o número do arquivo na URL.

### Objetivo
Baixar a transcrição de outro usuário que contenha suas credenciais e usá-las para fazer login.

### Passos Detalhados

1. Acesse a funcionalidade de "Live chat" no laboratório.
2. Envie algumas mensagens e clique em "View transcript" para baixar sua transcrição.
3. Observe a URL de download. Ela aponta para um arquivo numerado:
   ```
   GET /download-transcript/2.txt
   ```
4. O arquivo `2.txt` é a sua transcrição. O arquivo `1.txt` pertence a outro usuário.
5. Modifique o número na URL para `1`:
   ```
   GET /download-transcript/1.txt
   ```
6. O arquivo será baixado contendo a transcrição de chat de outro usuário, que inclui suas credenciais:
   ```
   carlos: minha senha é senha123
   ```
7. Use as credenciais encontradas para fazer login como `carlos`.
8. O lab será resolvido ao fazer login com sucesso.

### O que foi explorado
Arquivos são nomeados sequencialmente sem qualquer token de acesso ou verificação de autorização. Qualquer usuário pode iterar os números para acessar arquivos de outros usuários.

---

---

# PARTE 2 — BUSINESS LOGIC VULNERABILITIES (Falhas de Lógica de Negócio)

## Conceitos Fundamentais

**Vulnerabilidades de lógica de negócio** são falhas no design e implementação de uma aplicação que permitem ao atacante provocar comportamentos não intencionados. Diferente de injeções e outros ataques técnicos, essas falhas exploram pressupostos incorretos que os desenvolvedores fizeram sobre como os usuários interagiriam com o sistema.

### Origens das Vulnerabilidades

- **Confiança excessiva em controles client-side**: assumir que validações no navegador são suficientes
- **Falta de validação de entrada**: não tratar dados inesperados (valores negativos, strings muito longas, tipos errados)
- **Suposições sobre fluxo do usuário**: prever apenas fluxos de uso legítimo e sequencial
- **Sistemas complexos**: equipes que não compreendem totalmente a aplicação como um todo
- **Falhas de estado**: não validar corretamente o estado atual do processo antes de executar ações

### Impacto Típico

- Bypass de autenticação e autorização
- Manipulação de preços e transações financeiras
- Obtenção de itens/serviços de graça
- Corrupção de integridade de dados
- Escalação de privilégios

---

# LABS DE BUSINESS LOGIC (11 Labs)

---

## Lab 1 — Excessive Trust in Client-Side Controls
**Nível:** Apprentice

### Conceito
A aplicação confia nos dados enviados pelo cliente (preço do produto) sem validar no servidor se esses valores correspondem aos preços reais. O preço é enviado como parâmetro na requisição de adicionar ao carrinho.

### Objetivo
Comprar a jaqueta de couro "Lightweight l33t leather jacket" (que custa $1337.00) por um preço manipulado.

### Credenciais
- Usuário: `wiener:peter`
- Crédito disponível: $100

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Navegue até o produto "Lightweight l33t leather jacket".
3. Clique em "Add to cart" e intercepte a requisição no Burp Suite.
4. Observe o corpo da requisição POST:
   ```
   POST /cart
   productId=1&redir=PRODUCT&quantity=1&price=133700
   ```
   O preço está em centavos (`133700` = $1337.00).
5. No Burp Repeater, modifique o parâmetro `price` para `1` (1 centavo = $0.01):
   ```
   productId=1&redir=PRODUCT&quantity=1&price=1
   ```
6. Envie a requisição. O produto será adicionado ao carrinho por $0.01.
7. Acesse o carrinho e finalize a compra — o preço exibido será $0.01.
8. Conclua o checkout. O lab será resolvido.

### O que foi explorado
O servidor aceita o preço enviado pelo cliente sem verificar contra o preço real cadastrado no banco de dados. Nunca confie em dados enviados pelo cliente para valores financeiros — sempre recalcule no servidor.

---

## Lab 2 — High-Level Logic Vulnerability
**Nível:** Apprentice

### Conceito
A aplicação não valida se a quantidade adicionada ao carrinho é positiva. É possível adicionar quantidades negativas de produtos, reduzindo o total do carrinho a valores muito baixos ou negativos.

### Objetivo
Usar quantidades negativas para comprar a jaqueta pelo valor máximo do crédito disponível ($100).

### Credenciais
- Usuário: `wiener:peter`
- Crédito disponível: $100

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Adicione o produto "Lightweight l33t leather jacket" ao carrinho.
3. Intercepte a requisição de "Add to cart" no Burp Suite:
   ```
   POST /cart
   productId=1&redir=PRODUCT&quantity=1
   ```
4. Envie ao Burp Repeater e modifique `quantity` para um valor **negativo**:
   ```
   productId=1&redir=PRODUCT&quantity=-1
   ```
   Isso remove o produto e cria crédito negativo no valor do produto.
5. A ideia é: adicionar 1 jaqueta (valor positivo), depois adicionar quantidades negativas de outro produto mais barato para ajustar o total.
6. Estratégia específica:
   - Adicione 1 jaqueta ($1337.00) ao carrinho.
   - Adicione outro produto (ex: produto de $2.00) com quantidade `-130`:
     ```
     productId=2&redir=PRODUCT&quantity=-130
     ```
     Isso subtrai $260 do total → total fica ~$1077.
   - Ajuste as quantidades negativas para que o total do carrinho fique entre $0.01 e $100.00.
7. Quando o total estiver dentro do crédito disponível, finalize a compra.

### Cálculo de Exemplo
- Jaqueta: $1337.00
- Produto 2 a $7.00, quantidade -99: $1337 - $693 = $644
- Continue adicionando negativos até atingir < $100
- Total dentro do crédito → finalizar compra

### O que foi explorado
A aplicação verifica se o total do carrinho não é negativo (recusa compra negativa), mas não verifica se as quantidades individuais são positivas. Isso permite ajuste arbitrário do total.

---

## Lab 3 — Inconsistent Security Controls
**Nível:** Apprentice

### Conceito
A aplicação tem uma funcionalidade exclusiva para usuários com email de domínio corporativo (`@dontwannacry.com`). Porém, qualquer usuário pode atualizar seu email após o registro, incluindo para esse domínio corporativo, sem que a aplicação verifique se o email realmente pertence ao usuário.

### Objetivo
Registrar uma conta, atualizar o email para um endereço `@dontwannacry.com` e acessar o painel administrativo restrito a funcionários.

### Passos Detalhados

1. Acesse a página de registro da aplicação.
2. Registre uma nova conta usando o servidor de email do laboratório (fornecido na interface do lab). Use um email como:
   ```
   qualquercoisa@exploit-server-id.exploit-server.net
   ```
3. Confirme o email de ativação enviado para o servidor de email do lab.
4. Faça login com a nova conta.
5. Acesse a página "My Account" e localize o campo de atualização de email.
6. Atualize o email para:
   ```
   qualquercoisa@dontwannacry.com
   ```
7. Salve a alteração — a aplicação não envia email de confirmação para o novo endereço e aceita diretamente.
8. Acesse `/admin` — como seu email agora é do domínio `@dontwannacry.com`, o acesso é liberado.
9. Delete o usuário `carlos`.

### O que foi explorado
A verificação de "funcionário" é feita pelo domínio do email, mas a troca de email não requer verificação do novo endereço. Isso cria uma inconsistência: o critério de segurança pode ser satisfeito simplesmente digitando um email de qualquer domínio.

---

## Lab 4 — Flawed Enforcement of Business Rules
**Nível:** Apprentice

### Conceito
A aplicação tem dois cupons de desconto: `NEWCUST5` (dado ao se cadastrar no newsletter) e `SIGNUP30` (dado ao se registrar). A regra de negócio impede usar o mesmo cupom duas vezes consecutivas, mas não impede alternar entre os dois cupons indefinidamente.

### Objetivo
Usar os dois cupons alternadamente para reduzir o preço da jaqueta o suficiente para comprá-la com o crédito disponível.

### Credenciais
- Usuário: `wiener:peter`
- Crédito disponível: $100

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Role até o final da página inicial e cadastre-se no newsletter para obter o cupom `NEWCUST5`.
3. Acesse a página da jaqueta e adicione ao carrinho.
4. Acesse o carrinho e aplique o cupom `NEWCUST5` — desconto de $5.
5. Em seguida, aplique o cupom `SIGNUP30` — desconto de 30%.
6. Tente aplicar `NEWCUST5` novamente — será aceito novamente (a aplicação só bloqueia o mesmo cupom **consecutivo**).
7. Aplique `SIGNUP30` novamente.
8. Continue alternando os cupons (`NEWCUST5` → `SIGNUP30` → `NEWCUST5` → `SIGNUP30` ...) até o preço cair abaixo de $100.
9. Finalize a compra com o crédito disponível.

### Número de alternâncias necessárias
Cada ciclo completo (NEWCUST5 + SIGNUP30) reduz o preço. Continue até o total ser inferior ao crédito disponível ($100).

### O que foi explorado
A regra de "não pode usar o mesmo cupom duas vezes seguidas" é implementada corretamente, mas não há controle sobre o uso alternado. A lógica de negócio precisa verificar o histórico completo de uso, não apenas a última aplicação.

---

## Lab 5 — Low-Level Logic Flaw
**Nível:** Practitioner

### Conceito
A aplicação usa um inteiro de 32 bits com sinal para armazenar o preço total do carrinho. Ao adicionar quantidades suficientes de um produto caro, o valor ultrapassa o máximo permitido (`2.147.483.647`) e ocorre um overflow aritmético, fazendo o preço "girar" para valores negativos.

### Objetivo
Explorar o overflow para fazer o total do carrinho ficar negativo e depois ajustá-lo para um valor entre $0.01 e $100.00.

### Credenciais
- Usuário: `wiener:peter`
- Crédito disponível: $100

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Adicione 1 unidade da jaqueta ao carrinho e intercepte a requisição:
   ```
   POST /cart
   productId=1&redir=PRODUCT&quantity=1
   ```
3. No Burp Intruder, configure a requisição para atacar com payloads nulos (sem modificar parâmetros) repetidamente com `quantity=99` (máximo permitido pelo formulário, mas aceito diretamente):
   - Vá para o Burp Intruder
   - Tipo: Sniper
   - Posição: selecione o valor de `quantity`
   - Payload: lista de números, ou use "Null payloads" com valor fixo `99`
   - Configure para enviar **323 requisições** (número necessário para overflow)
   - Pool de recursos: **1 requisição concorrente** (para garantir consistência)
4. Execute o ataque. Monitore o total do carrinho. Após as 323 requisições, o preço total ultrapassará `2.147.483.647` e se tornará **negativo**.
5. O total agora está em torno de `-$2.1 bilhões`. Você precisa ajustá-lo para ficar entre $0.01 e $100.
6. Adicione um produto barato (ex: "Sprout More Brain Power" a $2.32) em quantidades calculadas para compensar o valor negativo e trazer o total para dentro do crédito disponível:
   - Calcule: `(-valor_negativo_atual) / preco_produto_barato = quantidade_necessaria`
   - Exemplo: se total = -$2.100.000, adicione ~905.172 unidades do produto a $2.32
   - Use o Burp Repeater para enviar a quantidade correta
7. Quando o total estiver entre $0.01 e $100.00, finalize a compra.

### O que foi explorado
Overflow de inteiro (integer overflow) em variáveis de preço. O servidor não valida se o total acumulado ultrapassa os limites do tipo de dado. Use tipos de ponto flutuante ou faça validação de intervalo em cada operação.

---

## Lab 6 — Inconsistent Handling of Exceptional Input
**Nível:** Practitioner

### Conceito
A aplicação trunca endereços de email muito longos para um número máximo de caracteres (255). Ao criar um email longo com o domínio corporativo (`@dontwannacry.com`) posicionado de forma que caia exatamente dentro do limite após o truncamento, é possível "enganar" a validação de domínio.

### Objetivo
Registrar uma conta com um email crafatado para que, após o truncamento pelo servidor, o domínio efetivo seja `@dontwannacry.com`.

### Passos Detalhados

1. Acesse a página de registro.
2. Use o servidor de email do laboratório para receber o email de confirmação.
3. Monte um email estrategicamente longo. O objetivo é que após o truncamento em 255 caracteres, o domínio final seja `@dontwannacry.com`.
   
   Estrutura do email:
   ```
   [padding]@dontwannacry.com.exploit-[id].exploit-server.net
   ```
   
   Cálculo:
   - `@dontwannacry.com` tem 17 caracteres
   - O limite é 255 caracteres
   - O email completo deve ter mais de 255 caracteres
   - Após o truncamento em 255, o resultado deve terminar em `@dontwannacry.com`
   
   Exemplo de email:
   ```
   aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa@dontwannacry.com.exploit-0ab1.exploit-server.net
   ```
   A parte `aaaa...a` tem comprimento calculado para que `@dontwannacry.com` seja o último domínio após o truncamento.
   
   Fórmula: comprimento do padding = 255 - len("@dontwannacry.com") = 238 caracteres antes do `@`.
   
   Então: 238 caracteres `a` + `@dontwannacry.com` = 255 caracteres → após truncar, o email é `aaa...a@dontwannacry.com`.

4. Registre a conta com esse email. O email de confirmação será enviado para o exploit server (já que o endereço real inclui o domínio do exploit server após o truncamento).
5. Confirme o email e faça login.
6. A aplicação verifica o domínio do email cadastrado e vê `@dontwannacry.com` — libera acesso ao painel admin.
7. Acesse `/admin` e delete `carlos`.

### O que foi explorado
O sistema valida o domínio do email, mas não considera que o próprio processo de truncamento pode criar um domínio diferente do original. Validar o email completo antes e depois do truncamento, ou rejeitar emails acima do limite, seria a solução correta.

---

## Lab 7 — Weak Isolation on Dual-Use Endpoint
**Nível:** Practitioner

### Conceito
O endpoint de mudança de senha (`/my-account/change-password`) serve tanto para usuários normais (que precisam da senha atual) quanto para admins (que podem mudar senha de outros usuários sem a senha atual). A lógica decide o comportamento com base nos parâmetros enviados — se o parâmetro `current-password` não estiver presente, assume que é uma operação admin. Qualquer usuário pode omitir esse parâmetro.

### Objetivo
Omitir o parâmetro `current-password` e alterar o parâmetro `username` para `administrator`, efetivamente redefinindo a senha do administrador sem conhecê-la.

### Credenciais
- Usuário: `wiener:peter`

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Acesse "My Account" e vá para a funcionalidade de mudança de senha.
3. Preencha os campos e clique em "Change password". Intercepte a requisição no Burp Suite:
   ```
   POST /my-account/change-password
   username=wiener&current-password=peter&new-password-1=novasenha&new-password-2=novasenha
   ```
4. Envie ao Burp Repeater.
5. Modifique a requisição:
   - Troque `username` de `wiener` para `administrator`
   - **Remova completamente** o parâmetro `current-password` (não deixe vazio, remova da requisição)
   - Defina uma nova senha que você escolher:
   ```
   POST /my-account/change-password
   username=administrator&new-password-1=hacker123&new-password-2=hacker123
   ```
6. Envie a requisição — o servidor processará como uma operação administrativa e alterará a senha do `administrator`.
7. Faça logout.
8. Faça login como `administrator` com a nova senha (`hacker123`).
9. Acesse o painel admin e delete `carlos`.

### O que foi explorado
O endpoint usa a presença/ausência de parâmetros para determinar o nível de privilégio da operação, em vez de verificar a sessão do usuário. Sempre verifique o papel do usuário no servidor, independentemente dos parâmetros enviados.

---

## Lab 8 — Insufficient Workflow Validation
**Nível:** Practitioner

### Conceito
O fluxo de compra tem etapas distintas: adicionar ao carrinho → checkout → pagamento → confirmação. A aplicação não valida se as etapas anteriores foram realmente concluídas com sucesso antes de processar a confirmação do pedido. É possível pular diretamente para a etapa de confirmação.

### Objetivo
Pular a etapa de pagamento e confirmar um pedido da jaqueta cara sem ter fundos suficientes.

### Credenciais
- Usuário: `wiener:peter`
- Crédito disponível: $100

### Passos Detalhados

1. Faça login como `wiener:peter`.
2. Adicione um produto barato ao carrinho (que você pode pagar com $100).
3. Finalize a compra do produto barato. Observe as requisições no histórico do Burp Proxy:
   - `POST /cart/checkout` — processa o pagamento
   - `GET /cart/order-confirmation?order-confirmed=true` — confirmação do pedido
4. Envie a requisição `GET /cart/order-confirmation?order-confirmed=true` ao **Burp Repeater**.
5. Esvazie o carrinho e adicione a jaqueta cara ($1337.00).
6. Tente fazer checkout — você receberá um erro como `GET /cart?err=INSUFFICIENT_FUNDS`.
7. No Burp Repeater, reenvie a requisição de confirmação que você salvou:
   ```
   GET /cart/order-confirmation?order-confirmed=true HTTP/1.1
   Host: seu-lab.web-security-academy.net
   Cookie: session=[seu-cookie]
   ```
8. O servidor processará a confirmação sem verificar se o pagamento foi realizado com sucesso.
9. O pedido da jaqueta será confirmado e o lab será resolvido.

### O que foi explorado
O servidor trata a confirmação como etapa independente, sem verificar o estado do fluxo de compra. Cada etapa do workflow deve validar que as etapas anteriores foram completadas com sucesso.

---

## Lab 9 — Authentication Bypass via Flawed State Machine
**Nível:** Practitioner

### Conceito
O processo de login tem duas etapas: autenticação (usuário/senha) e seleção de papel/role. Se a segunda etapa for interceptada e descartada (nunca enviada), a aplicação assume um papel padrão que resulta em privilégios elevados em vez de negar o acesso.

### Objetivo
Fazer login e descartar a requisição de seleção de role para que a aplicação atribua automaticamente o papel de administrador.

### Credenciais
- Usuário: `wiener:peter`

### Passos Detalhados

1. Configure o Burp Suite para interceptar requisições (Proxy > Intercept ON).
2. Inicie o login com `wiener:peter`.
3. A primeira requisição `POST /login` com credenciais é enviada e você é redirecionado para a seleção de papel (role selector page).
4. A próxima requisição será algo como:
   ```
   POST /role-selector
   role=user
   ```
   ou o servidor pode carregar uma página com opções de role.
5. **Não envie essa requisição.** No Burp, clique em "Drop" (descartar) a requisição para a página/ação de seleção de role.
6. Desligue o Intercept (Intercept OFF).
7. No navegador, navegue diretamente para `/`:
   ```
   GET /
   ```
8. A aplicação, não sabendo que a seleção de role foi pulada, atribui um role padrão — que resulta em acesso de administrador.
9. Acesse `/admin` — você terá acesso completo.
10. Delete `carlos`.

### O que foi explorado
A máquina de estado do login assume que o usuário sempre completará todas as etapas. Se uma etapa é pulada, o estado resultante é indefinido e pode resultar em privilégios inesperados. Sempre defina um estado padrão seguro (menor privilégio).

---

## Lab 10 — Infinite Money Logic Flaw
**Nível:** Practitioner

### Conceito
A aplicação permite comprar gift cards de $10 por $7 (usando um cupom de 30% de desconto do newsletter). O gift card pode ser resgatado por $10 de crédito. Isso cria um ciclo lucrativo: gastar $7 para ganhar $10, gerando $3 de lucro por iteração. Automatizando via macros do Burp, é possível acumular crédito suficiente para comprar a jaqueta.

### Objetivo
Automatizar o ciclo de compra e resgate de gift cards até acumular crédito suficiente para comprar a jaqueta ($1337.00).

### Credenciais
- Usuário: `wiener:peter`
- Crédito inicial: $100

### Passos Detalhados

**Fase 1: Entender o ciclo manualmente**

1. Faça login como `wiener:peter`.
2. Role a página inicial até o final e inscreva-se no newsletter para obter o cupom `SIGNUP30`.
3. Navegue até o produto "Gift Card" ($10.00) e adicione ao carrinho.
4. Vá ao carrinho, aplique o cupom `SIGNUP30` (30% de desconto → gift card por $7.00).
5. Finalize a compra. Note o código do gift card na confirmação do pedido.
6. Acesse "My Account" e resgate o gift card — você recebe $10.00 de crédito.
7. Resultado: gastou $7, ganhou $10 → lucro de $3 por ciclo.

**Fase 2: Configurar o Macro no Burp Suite**

8. Acesse o Burp Suite > Settings > Sessions > Session Handling Rules > Add.
9. Defina o escopo para incluir o lab atual.
10. Em "Rule Actions", adicione "Run a macro".
11. Clique em "Add" para criar um novo macro e selecione as seguintes requisições do histórico proxy na ordem:
    ```
    1. POST /cart                          (adicionar gift card ao carrinho)
    2. POST /cart/coupon                   (aplicar cupom SIGNUP30)
    3. POST /cart/checkout                 (fazer checkout)
    4. GET /cart/order-confirmation?order-confirmed=true  (confirmar pedido)
    5. POST /gift-card                     (resgatar gift card)
    ```
12. Para a requisição `GET /cart/order-confirmation`, configure em "Parameter Handling" para extrair o código do gift card da resposta.
13. Para a requisição `POST /gift-card`, configure para usar o código extraído na etapa anterior.
14. Teste o macro clicando em "Test macro" e verifique que o ciclo completo funciona.

**Fase 3: Automatizar com Intruder**

15. Navegue para `GET /my-account` no histórico do proxy e envie para o Burp Intruder.
16. No Intruder:
    - Tipo de ataque: Sniper
    - Posição: Selecione qualquer posição (ou use § em algum parâmetro irrelevante)
    - Payloads: "Null payloads" → Gerar **412 payloads** (cada um = $3 de lucro → 412 × $3 = $1.236 > $1.337 com o inicial de $100)
    - Pool de recursos: **1 requisição concorrente** (requisições devem ser sequenciais para garantir a ordem)
17. Inicie o ataque e aguarde a conclusão.
18. Ao terminar, você terá crédito suficiente. Navegue à loja, adicione a jaqueta ao carrinho e finalize a compra.

### O que foi explorado
Uma promoção legítima (desconto de 30% em gift cards) combinada com a possibilidade de resgatar gift cards cria um ciclo econômico exploitável. O design de negócio não considerou que o mesmo item poderia ser comprado e revendido repetidamente.

---

## Lab 11 — Authentication Bypass via Encryption Oracle
**Nível:** Expert

### Conceito
A aplicação usa um cookie `stay-logged-in` com formato `username:timestamp` criptografado com um algoritmo de bloco (AES-128-CBC). A aplicação expõe dois "oráculos":
1. **Oracle de criptografia**: o campo de email no formulário de notificação criptografa texto arbitrário e reflete o ciphertext no cookie.
2. **Oracle de descriptografia**: o cookie `notification` descriptografa texto arbitrário e exibe o resultado (ou erro) na resposta.

Combinando os dois oráculos, é possível forjar um cookie `stay-logged-in` válido para o `administrator`.

### Objetivo
Usar os oráculos de criptografia e descriptografia para criar um cookie `stay-logged-in` forjado para `administrator` e acessar o painel admin.

### Credenciais
- Usuário: `wiener:peter`

### Passos Detalhados

**Fase 1: Entender os oráculos**

1. Faça login como `wiener:peter` com a opção "Stay logged in" marcada. Observe os cookies:
   - `session=...` — cookie de sessão
   - `stay-logged-in=...` — cookie criptografado

2. Navegue para o endpoint que gera mensagens de notificação por email (ex: uma página de produto com formulário de feedback).

3. Use o Burp Repeater para entender os dois oráculos:
   - **Oracle de criptografia**: requisição que aceita um email e retorna um ciphertext no header `Set-Cookie: notification=...`
   - **Oracle de descriptografia**: envie um ciphertext no cookie `notification=...` e observe o texto descriptografado na resposta

**Fase 2: Descriptografar o cookie atual**

4. Copie o valor do cookie `stay-logged-in` atual.
5. Na requisição de descriptografia, cole o valor no cookie `notification`:
   ```
   GET /
   Cookie: notification=[stay-logged-in-value]
   ```
6. A resposta revelará o conteúdo descriptografado, ex:
   ```
   wiener:1703001234567
   ```
   Isso confirma o formato: `username:timestamp`.
7. **Anote o timestamp** — você precisará dele.

**Fase 3: Criptografar o valor alvo**

8. O objetivo é criptografar `administrator:timestamp` usando o oracle de criptografia.
9. Envie uma requisição ao oracle de criptografia com o email:
   ```
   email=administrator:1703001234567
   ```
10. Observe o ciphertext retornado no cookie `notification`.
11. **Problema**: o oracle criptografa `Invalid email address: administrator:timestamp` — o prefixo `Invalid email address: ` é adicionado automaticamente (23 bytes).
12. Você precisa eliminar esse prefixo do ciphertext.

**Fase 4: Eliminar o prefixo usando manipulação de blocos CBC**

AES-CBC criptografa em blocos de 16 bytes. O prefixo `Invalid email address: ` tem 23 bytes:
- Bloco 1 (bytes 0-15): `Invalid email ad`
- Bloco 2 (bytes 16-31): `dress: administr` (os primeiros 7 bytes do bloco 2 são do prefixo)

Para eliminar os 23 bytes do prefixo, você precisa que seus dados comecem exatamente no início de um bloco:
- Adicione **9 bytes de padding** antes do valor alvo para empurrar `administrator` para o início do bloco 3:
  ```
  email=xxxxxxxxxadministrator:1703001234567
  ```
  Agora: `Invalid email address: xxxxxxxxx` ocupa exatamente 32 bytes (2 blocos completos), e `administrator:...` começa no bloco 3.

13. Envie o email com os 9 bytes de padding e obtenha o ciphertext.

**Fase 5: Remover os blocos do prefixo**

14. Copie o ciphertext do cookie `notification`.
15. No Burp Decoder, aplique:
    - URL decode
    - Base64 decode
16. O resultado é o ciphertext em bytes. Os primeiros 32 bytes são os 2 blocos do prefixo.
17. **Delete os primeiros 32 bytes** (2 blocos de 16 bytes cada).
18. Recodifique o resultado:
    - Base64 encode
    - URL encode
19. Verifique o resultado usando o oracle de descriptografia: envie o ciphertext manipulado no cookie `notification` e confirme que o resultado é `administrator:1703001234567`.

**Fase 6: Usar o cookie forjado**

20. Substitua o valor do cookie `stay-logged-in` pelo ciphertext forjado e recodificado.
21. Navegue para `/admin` com esse cookie — a aplicação descriptografará o cookie, verá `administrator:timestamp` e concederá acesso de administrador.
22. Delete o usuário `carlos`.

### Resumo do que manipular
| Etapa | Ação |
|-------|------|
| 1 | Descriptografar `stay-logged-in` atual → `wiener:timestamp` |
| 2 | Criptografar `xxxxxxxxxadministrator:timestamp` → ciphertext longo |
| 3 | Remover primeiros 32 bytes do ciphertext (prefixo de 2 blocos) |
| 4 | Usar ciphertext resultante como `stay-logged-in` |

### O que foi explorado
A aplicação expõe oráculos criptográficos que permitem criptografar e descriptografar dados arbitrários. Em CBC, os blocos são independentes — remover blocos iniciais do ciphertext remove os bytes correspondentes do plaintext. Nunca exponha oráculos de criptografia em funcionalidades acessíveis ao usuário.

---

# REFERÊNCIA RÁPIDA

## Tabela de Labs — Access Control

| # | Lab | Nível | Técnica Principal | Objetivo |
|---|-----|-------|-------------------|----------|
| 1 | Unprotected admin functionality | Apprentice | robots.txt disclosure | Delete carlos |
| 2 | Unpredictable URL | Apprentice | JavaScript source leak | Delete carlos |
| 3 | Role via request parameter | Apprentice | Cookie manipulation | Delete carlos |
| 4 | Role via user profile | Apprentice | Mass assignment (roleid) | Delete carlos |
| 5 | URL-based bypass | Apprentice | X-Original-URL header | Delete carlos |
| 6 | Method-based bypass | Apprentice | HTTP method switching | Upgrade to admin |
| 7 | Multi-step no control | Practitioner | Skip to confirmed=true | Upgrade to admin |
| 8 | Referer-based | Practitioner | Forjar header Referer | Upgrade to admin |
| 9 | ID via parameter | Apprentice | IDOR simples | API key de carlos |
| 10 | Unpredictable user IDs | Apprentice | GUID via blog post | API key de carlos |
| 11 | Data leakage in redirect | Apprentice | Interceptar resposta 302 | API key de carlos |
| 12 | Password disclosure | Apprentice | IDOR + HTML source | Senha do admin |
| 13 | IDOR via file number | Apprentice | Iterar número de arquivo | Login como carlos |

## Tabela de Labs — Business Logic

| # | Lab | Nível | Técnica Principal | Objetivo |
|---|-----|-------|-------------------|----------|
| 1 | Excessive trust client-side | Apprentice | Alterar parâmetro price=1 | Comprar jaqueta |
| 2 | High-level logic | Apprentice | Quantidade negativa | Comprar jaqueta |
| 3 | Inconsistent security controls | Apprentice | Atualizar email para @dontwannacry.com | Delete carlos |
| 4 | Flawed business rules | Apprentice | Alternar cupons repetidamente | Comprar jaqueta |
| 5 | Low-level logic flaw | Practitioner | Integer overflow no preço | Comprar jaqueta |
| 6 | Exceptional input | Practitioner | Email truncado para domínio corporativo | Delete carlos |
| 7 | Weak isolation dual-use | Practitioner | Remover current-password, username=admin | Delete carlos |
| 8 | Insufficient workflow | Practitioner | Pular para order-confirmation | Comprar jaqueta |
| 9 | Flawed state machine | Practitioner | Descartar role-selector | Delete carlos |
| 10 | Infinite money | Practitioner | Macro Burp: ciclo gift card | Comprar jaqueta |
| 11 | Encryption oracle | Expert | Manipulação de blocos CBC | Delete carlos |

## Payloads e Valores de Referência Rápida

```
# Access Control
Cookie: Admin=true
roleid=2
X-Original-URL: /admin
Referer: https://[lab]/admin
GET /my-account?id=carlos
GET /my-account?id=administrator
GET /download-transcript/1.txt
POST /admin-roles: action=upgrade&confirmed=true&username=wiener

# Business Logic
price=1
quantity=-99
email=aaa...a@dontwannacry.com (238 'a' + @dontwannacry.com)
Cupons: NEWCUST5, SIGNUP30 (alternar)
Integer overflow: 323 requisições com quantity=99
Remover parâmetro current-password
GET /cart/order-confirmation?order-confirmed=true (reenviar)
Descartar POST /role-selector
Macro Burp: 412 iterações com 1 thread
CBC: remover primeiros 32 bytes + 9 bytes de padding
```

---

*Fonte: PortSwigger Web Security Academy — https://portswigger.net/web-security/access-control e https://portswigger.net/web-security/logic-flaws*
