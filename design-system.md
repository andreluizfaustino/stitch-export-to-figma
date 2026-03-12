==========================================================
SOCIALGENAI — DESIGN SYSTEM (BLOCO 1 FIXO)
Inspiração: shadcn/ui · Estilo: Slate dark · Azul corporativo
Cole este bloco no início de TODOS os prompts do Stitch
==========================================================

## IDENTIDADE DO PRODUTO
Nome: SocialGenAI
Tipo: Backoffice SaaS — Gestão de Redes Sociais com IA
Tema padrão: Dark mode (com suporte a light mode via data-theme="light")
Estilo visual: Clean, minimal, profissional — referência direta: shadcn/ui + Vercel Dashboard

---

## TIPOGRAFIA
- Fonte única: Geist (sans-serif) para todo o sistema
- Fonte mono: Geist Mono para tokens, códigos, chaves de API
- Import: https://fonts.googleapis.com/css2?family=Geist:wght@300;400;500;600;700&family=Geist+Mono:wght@400;500

Hierarquia:
- Page Heading:   Geist 700, 28px, letter-spacing -0.02em
- Section Title:  Geist 600, 18px, letter-spacing -0.01em
- Card Title:     Geist 600, 14px, letter-spacing -0.01em
- Body:           Geist 400, 14px, line-height 1.5
- Small / Muted:  Geist 400, 13px, cor muted-foreground
- Label:          Geist 500, 13px
- Caption:        Geist 500, 12px
- Mono:           Geist Mono 500, 12px (tokens, IDs, códigos)

---

## VARIÁVEIS CSS — DARK MODE (padrão)

:root {
  /* Backgrounds */
  --background:          #020817;   /* fundo da página */
  --card:                #0f172a;   /* cards, painéis, sidebar área de conteúdo */
  --muted:               #1e293b;   /* fundos sutis, thead de tabela, hover */
  --input:               #1e293b;   /* fundo de inputs */

  /* Texto */
  --foreground:          #f8fafc;   /* texto principal */
  --muted-foreground:    #64748b;   /* texto secundário, hints, placeholders */

  /* Marca — Azul */
  --primary:             #3b82f6;
  --primary-foreground:  #ffffff;
  --primary-hover:       #2563eb;
  --primary-subtle:      rgba(59,130,246,0.12);
  --primary-ring:        rgba(59,130,246,0.25);

  /* Semânticas */
  --success:             #22c55e;
  --success-subtle:      rgba(34,197,94,0.12);
  --warning:             #f59e0b;
  --warning-subtle:      rgba(245,158,11,0.12);
  --destructive:         #ef4444;
  --destructive-subtle:  rgba(239,68,68,0.12);

  /* Bordas */
  --border:              #1e293b;
  --border-hover:        #334155;
  --ring:                #3b82f6;

  /* Sidebar */
  --sidebar-bg:          #0a1628;
  --sidebar-border:      #1e293b;
  --sidebar-active-bg:   rgba(59,130,246,0.1);
  --sidebar-active-color:#60a5fa;
  --sidebar-hover-bg:    #1e293b;

  /* Raios */
  --radius:              0.5rem;    /* 8px — padrão de todos os componentes */
}

/* LIGHT MODE — aplicar via data-theme="light" no <html> */
[data-theme="light"] {
  --background:          #ffffff;
  --card:                #ffffff;
  --muted:               #f1f5f9;
  --input:               #ffffff;
  --foreground:          #0f172a;
  --muted-foreground:    #64748b;
  --primary:             #2563eb;
  --primary-hover:       #1d4ed8;
  --primary-subtle:      rgba(37,99,235,0.08);
  --primary-ring:        rgba(37,99,235,0.2);
  --success:             #16a34a;
  --warning:             #d97706;
  --destructive:         #dc2626;
  --border:              #e2e8f0;
  --border-hover:        #cbd5e1;
  --ring:                #2563eb;
  --sidebar-bg:          #f8fafc;
  --sidebar-border:      #e2e8f0;
  --sidebar-active-bg:   rgba(37,99,235,0.08);
  --sidebar-active-color:#2563eb;
  --sidebar-hover-bg:    #f1f5f9;
}

---

## COMPONENTES

### Botão Primário (btn-default)
- background: var(--primary) → #3b82f6
- color: white
- height: 36px · padding: 0 16px · border-radius: var(--radius)
- font: Geist 500, 13px, letter-spacing -0.01em
- hover: background var(--primary-hover) #2563eb
- focus: box-shadow 0 0 0 3px var(--primary-ring)
- Tamanhos: sm (28px / 0 12px / 12px) · lg (44px / 0 24px / 14px)

### Botão Secondary
- background: var(--muted) #1e293b · color: var(--foreground)
- border: 1px solid var(--border)
- hover: background var(--border)

### Botão Outline
- background: transparent · color: var(--foreground)
- border: 1px solid var(--border)
- hover: background var(--muted)

### Botão Ghost
- background: transparent · color: var(--muted-foreground)
- border: none
- hover: background var(--muted) · color var(--foreground)

### Botão Destructive
- background: var(--destructive) #ef4444 · color: white
- hover: opacity 0.9

### Botão Ícone
- width/height: 36px · padding: 0
- background: transparent · border: 1px solid var(--border)
- color: var(--muted-foreground)
- hover: background var(--muted) · color var(--foreground)

---

### Input / Textarea
- height: 36px (textarea: min-height 80px)
- background: var(--input) #1e293b
- border: 1px solid var(--border)
- border-radius: var(--radius)
- padding: 0 12px (textarea: 10px 12px)
- font: Geist 400, 13px, color var(--foreground)
- placeholder: var(--muted-foreground)
- focus: border-color var(--ring) + box-shadow 0 0 0 3px var(--primary-ring)
- error: border-color var(--destructive) + box-shadow 0 0 0 3px var(--destructive-subtle)
- disabled: opacity 0.5

### Label
- font: Geist 500, 13px · color: var(--foreground) · margin-bottom: 6px

### Input Hint
- font: Geist 400, 12px · color: var(--muted-foreground)
- error hint: color var(--destructive)

---

### Badge
- border-radius: 999px · padding: 2px 8px
- font: Geist 500, 11px

Variações:
- default:     bg var(--muted), cor var(--foreground), border var(--border)
- primary:     bg var(--primary-subtle), cor #60a5fa, border rgba(59,130,246,0.2)
- success:     bg var(--success-subtle), cor #4ade80, border rgba(34,197,94,0.2)
- warning:     bg var(--warning-subtle), cor #fbbf24, border rgba(245,158,11,0.2)
- destructive: bg var(--destructive-subtle), cor #f87171, border rgba(239,68,68,0.2)
- outline:     bg transparente, cor var(--muted-foreground), border var(--border)

Badge dot (6px, border-radius 50%): cor equivalente ao badge · success/warning/destructive têm box-shadow glow

---

### Card
- background: var(--card) #0f172a
- border: 1px solid var(--border)
- border-radius: calc(var(--radius) + 2px) = 10px
- card-header: padding 16px 20px 0
- card-content: padding 16px 20px
- card-footer: padding 12px 20px · border-top var(--border) · bg var(--muted) · flex justify-end gap 8px

Card vazio/CTA: border-style dashed

---

### Stat Card
- Igual ao card, padding 16px 20px
- stat-label: Geist 500, 12px, muted-foreground
- stat-value: Geist 600, 24px, letter-spacing -0.02em
- stat-change positivo: color var(--success) · negativo: color var(--destructive)

---

### Tabela
- wrapper: border 1px var(--border) · border-radius 10px · overflow hidden
- thead: background var(--muted)
- th: Geist 500, 12px, muted-foreground, padding 10px 16px, border-bottom
- td: Geist 400, 13px, foreground, padding 12px 16px, border-bottom
- tbody tr hover: background var(--muted)
- última linha: sem border-bottom

---

### Pills de Rede Social (OBRIGATÓRIO — sempre visíveis)
- border-radius: 999px · padding: 3px 10px
- font: Geist 500, 11px · border: 1px solid
- Instagram: bg rgba(225,48,108,0.08) · cor #e1306c · border rgba(225,48,108,0.2)
- TikTok:    bg rgba(238,29,82,0.08)  · cor #ee1d52 · border rgba(238,29,82,0.2)
- Facebook:  bg rgba(24,119,242,0.08) · cor #1877f2 · border rgba(24,119,242,0.2)
- Sempre incluir ícone identificador antes do nome

---

### Status de Conexão (dot com glow)
- dot: 7px × 7px, border-radius 50%
- Conectado:      #22c55e + box-shadow 0 0 5px #22c55e
- Token Expirado: #f59e0b + box-shadow 0 0 5px #f59e0b
- Erro:           #ef4444 + box-shadow 0 0 5px #ef4444
- Aguardando:     var(--muted-foreground), sem glow

---

## LAYOUT

### Sidebar (240px)
- background: var(--sidebar-bg) #0a1628
- border-right: 1px solid var(--sidebar-border)
- height: 100vh, sticky top 0
- Header (56px): logo mark azul 28×28 + nome "SocialGenAI" Geist 600 14px
- Nav items: padding 7px 8px · border-radius var(--radius) · Geist 450 13px
- Grupos com labels uppercase 11px muted
- Item ativo: bg var(--sidebar-active-bg) · cor var(--sidebar-active-color)
- Footer: user row com avatar circular (28px, bg primary) + nome + email

### Topbar (56px)
- background: var(--background)
- border-bottom: 1px solid var(--border)
- padding: 0 24px · sticky top 0 z-index 10
- page-title: Geist 600, 15px, letter-spacing -0.01em
- ações à direita: flex gap 8px

### Área de conteúdo
- padding: 24px
- background: var(--background)

---

## REGRAS OBRIGATÓRIAS
1. Dark mode como padrão · light mode via data-theme="light" no html
2. Sidebar SEMPRE visível em todas as telas
3. Pills coloridas de rede social SEMPRE presentes quando redes forem exibidas
4. Status de conexão SEMPRE com dot + glow colorido
5. Ações destrutivas: botão destructive + diálogo de confirmação
6. Inputs SEMPRE com label acima e hint abaixo quando necessário
7. Fonte Geist em todo o sistema — nunca usar Inter, Roboto ou system fonts
8. Tokens e chaves de API sempre em Geist Mono

==========================================================
FIM DO BLOCO 1 — adicione a instrução da jornada abaixo
==========================================================