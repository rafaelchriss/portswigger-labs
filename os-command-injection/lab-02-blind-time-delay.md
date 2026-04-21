# Lab 02 — Blind OS command injection with time delays

**Nível:** Practitioner
**URL:** https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays
**Categoria:** OS Command Injection

## Objetivo
Confirmar a existência de OS command injection cego causando um delay de 10 segundos na resposta via `ping` no parâmetro `email` do formulário de feedback.

## Vulnerabilidade
A aplicação é vulnerável a command injection no formulário de feedback, mas não retorna output dos comandos injetados. A única forma de confirmar a vulnerabilidade é medir o tempo de resposta — um delay deliberado prova que o comando foi executado.

## Passos para resolver
1. Navegar para o formulário de feedback e submeter qualquer valor.
2. Interceptar a requisição com o Burp Suite.
3. Modificar o parâmetro `email` com o payload abaixo.
4. Enviar e medir o tempo de resposta — deve demorar ~10 segundos a mais.

## Payload
```
email=test@test.com|| ping -c 10 127.0.0.1 ||
```

**Variação Windows:**
```
email=test@test.com|| ping -n 10 127.0.0.1 ||
```

## Por que funciona
`||` é o operador OR do shell: executa o segundo comando se o primeiro falhar. Os `||` adicionais ao final garantem que o payload funcione independentemente do que vier depois na linha de comando. `ping -c 10 127.0.0.1` envia 10 pacotes ICMP para o loopback com intervalo de ~1 segundo cada, totalizando ~10 segundos de execução. Se a resposta HTTP demorar esse tempo adicional, a injeção está confirmada — mesmo sem ver output.
