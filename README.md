# Victor — Design System

Sistema de design inspirado no template "Victor" do Framer (`victorr.framer.website`):
um portfólio dark, minimalista e tipograficamente expressivo.

> ⚠️ A URL original não pôde ser acessada da sandbox (rede restrita).
> Os tokens abaixo refletem o padrão visual desse tipo de portfólio Framer:
> fundo quase preto, texto em alto contraste, acento verde-limão, tipografia bold.

## Estrutura

```
.
├── tokens.css      # Variáveis CSS (cores, tipografia, espaçamento, motion)
├── components.css  # Classes utilitárias e componentes (btn, card, nav, form)
├── index.html      # Demo / showcase do sistema
└── README.md
```

## Como usar

```html
<link rel="stylesheet" href="tokens.css" />
<link rel="stylesheet" href="components.css" />
```

Abra `index.html` no navegador para visualizar o showcase.

## Foundations

### Color
Tema dark de alto contraste. Acento `--color-accent: #d4ff00` (lime) para CTAs.

| Token | Valor | Uso |
| --- | --- | --- |
| `--color-bg` | `#0a0a0a` | Fundo da página |
| `--color-bg-elevated` | `#111111` | Superfícies (cards) |
| `--color-surface` | `#1c1c1c` | Botão secundário, inputs |
| `--color-text-primary` | `#f5f5f5` | Texto principal |
| `--color-text-secondary` | `#a3a3a3` | Texto de apoio |
| `--color-border` | `#262626` | Bordas sutis |
| `--color-accent` | `#d4ff00` | CTA, focus, highlights |

### Typography
Escala modular ~1.25 com display tipo "fluido" via `clamp()`.

- **Display** — `clamp(3rem, 8vw, 7.5rem)`, `font-weight: 700`, `letter-spacing: -0.04em`
- **Sans** — Inter (corpo, UI)
- **Mono** — JetBrains Mono (eyebrow, tokens)

### Spacing
Base 4px (`--space-1` … `--space-32`).

### Radius
`6px` → `12px` → `20px` → `28px` → `pill (999px)`.

### Motion
`--ease-out: cubic-bezier(0.22, 1, 0.36, 1)`, durations `150 / 250 / 500ms`.
Respeita `prefers-reduced-motion`.

## Componentes

- `.nav` — barra flutuante, `backdrop-filter: blur(16px)`, formato pílula
- `.btn` — variantes `primary`, `secondary`, `ghost`; sizes `sm`, `lg`
- `.badge` — pílula com dot opcional (status "available")
- `.card` / `.card-project` — cartão de projeto com mídia + corpo
- `.input` / `.textarea` — controles de formulário com glow no focus
- `.hero` — bloco de abertura com display title

## Princípios

1. **Calmo, não silencioso** — superfícies escuras, mas com 1 acento vibrante.
2. **Tipografia primeiro** — o display title carrega a hierarquia.
3. **Espaço generoso** — secções com `padding-block: 6rem+`.
4. **Microinterações sutis** — `translateY(-1px)` em hover, glow em focus.
