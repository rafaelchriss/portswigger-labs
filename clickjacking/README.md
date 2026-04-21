# Clickjacking

Exploits e soluções dos labs de Clickjacking da PortSwigger Web Security Academy.

> Referência: https://portswigger.net/web-security/clickjacking

---

## Índice de Labs

| # | Arquivo | Nome | Nível |
|---|---------|------|-------|
| 01 | [lab-01-basic-csrf-token-protection.md](lab-01-basic-csrf-token-protection.md) | Basic Clickjacking with CSRF Token Protection | Apprentice |
| 02 | [lab-02-form-prefilled-from-url.md](lab-02-form-prefilled-from-url.md) | Clickjacking with Form Input Data Prefilled from URL Parameter | Apprentice |
| 03 | [lab-03-frame-buster-script.md](lab-03-frame-buster-script.md) | Clickjacking with a Frame Buster Script | Practitioner |
| 04 | [lab-04-dom-xss.md](lab-04-dom-xss.md) | Exploiting Clickjacking Vulnerability to Trigger DOM-based XSS | Practitioner |
| 05 | [lab-05-multistep.md](lab-05-multistep.md) | Multistep Clickjacking | Practitioner |

---

## Resumo das Técnicas

| Técnica | Labs |
|---------|------|
| iframe invisível básico sobre botão sensível | 01 |
| Pré-preenchimento de formulário via parâmetro GET na URL do iframe | 02 |
| Bypass de frame-buster com `sandbox="allow-forms"` | 03 |
| Encadeamento com DOM XSS via parâmetros na URL do iframe | 04 |
| Múltiplos decoys para ações com confirmação modal | 05 |

---

## Estrutura do Ataque Básico

```css
/* iframe alvo — invisível, camada superior */
iframe { opacity: 0.0001; z-index: 2; position: relative; }

/* decoy — visível, camada inferior */
div { z-index: 1; position: absolute; top: Xpx; left: Ypx; }
```

**Calibração:** Use `opacity: 0.5` para alinhar o decoy com o botão alvo, depois mude para `0.0001` antes de entregar.
