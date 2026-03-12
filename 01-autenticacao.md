==========================================================
SOCIALGENAI — JORNADA 1: AUTENTICAÇÃO
4 prompts prontos para usar no Stitch (ui.stitch.google)
Instrução: cole cada prompt em uma nova geração no Stitch
==========================================================


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TELA 1 — LOGIN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## DESIGN SYSTEM (obrigatório — não alterar)

Nome do produto: SocialGenAI — Backoffice SaaS de Gestão de Redes Sociais com IA
Tema: Dark mode. Fundo da página: #020817. Cards/painéis: #0f172a. Muted/inputs: #1e293b.
Cor primária: #3b82f6 (azul). Hover: #2563eb. Subtle: rgba(59,130,246,0.12). Ring: rgba(59,130,246,0.25).
Texto principal: #f8fafc. Texto secundário / muted: #64748b.
Bordas: #1e293b. Destructive: #ef4444. Success: #22c55e. Warning: #f59e0b.
Fonte: Geist (sans) para tudo · Geist Mono para tokens e códigos.
Tipografia: headings Geist 700 letter-spacing -0.02em · labels Geist 500 13px · body Geist 400 14px.
Border-radius padrão: 8px. Inputs: height 36px, border 1px #1e293b, focus border #3b82f6 + ring.
Botão primário: bg #3b82f6, branco, height 36px, radius 8px, hover #2563eb.
Botão outline: bg transparente, border #1e293b, cor #f8fafc, hover bg #1e293b.
Botão ghost: bg transparente, cor #64748b, hover bg #1e293b.
Estilo de referência: shadcn/ui + Vercel Dashboard. Clean, minimal, profissional.

## TELA A CRIAR: Login

Crie a tela de login do SocialGenAI seguindo rigorosamente o design system acima.

Layout:
- Tela centralizada verticalmente e horizontalmente, sem sidebar (tela pré-autenticação)
- Fundo: #020817 com textura sutil (noise ou grid de pontos muito discreto)
- Card central com largura máxima de 400px, bg #0f172a, border 1px #1e293b, border-radius 12px, padding 32px

Conteúdo do card (de cima para baixo):
1. Logo mark do SocialGenAI: quadrado 32×32px, bg #3b82f6, border-radius 8px, letra "S" branca Geist 700 · ao lado, texto "SocialGenAI" Geist 600 15px branco. Centralizado.
2. Espaçamento 24px
3. Heading "Bem-vindo de volta" — Geist 600, 22px, letter-spacing -0.02em, centralizado
4. Subtexto "Entre com sua conta para continuar" — Geist 400, 13px, #64748b, centralizado
5. Espaçamento 24px
6. Campo: Label "E-mail" + input tipo email, placeholder "seu@email.com"
7. Espaçamento 12px
8. Campo: Label "Senha" + input tipo password, placeholder "••••••••" + ícone de olho à direita para mostrar/ocultar senha
9. Link "Esqueceu sua senha?" alinhado à direita, Geist 400 12px, cor #3b82f6
10. Espaçamento 16px
11. Botão primário full-width "Entrar" — bg #3b82f6, branco, height 40px, radius 8px, Geist 500 14px
12. Espaçamento 24px
13. Rodapé do card: texto "Ao entrar, você concorda com os " + link "Termos de Uso" + " e " + link "Política de Privacidade" — Geist 400 11px #64748b, centralizado

Estados a mostrar (variações abaixo do card principal ou em anotações):
- Estado de erro: borda vermelha no input + mensagem de erro abaixo "E-mail ou senha incorretos" em #ef4444, 12px
- Estado de loading: botão "Entrar" com spinner e texto "Entrando..."

Não incluir: sidebar, topbar, navegação. Esta é uma tela isolada pré-login.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TELA 2 — RECUPERAR SENHA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## DESIGN SYSTEM (obrigatório — não alterar)

Nome do produto: SocialGenAI — Backoffice SaaS de Gestão de Redes Sociais com IA
Tema: Dark mode. Fundo da página: #020817. Cards/painéis: #0f172a. Muted/inputs: #1e293b.
Cor primária: #3b82f6 (azul). Hover: #2563eb. Subtle: rgba(59,130,246,0.12). Ring: rgba(59,130,246,0.25).
Texto principal: #f8fafc. Texto secundário / muted: #64748b.
Bordas: #1e293b. Destructive: #ef4444. Success: #22c55e. Warning: #f59e0b.
Fonte: Geist (sans) para tudo · Geist Mono para tokens e códigos.
Tipografia: headings Geist 700 letter-spacing -0.02em · labels Geist 500 13px · body Geist 400 14px.
Border-radius padrão: 8px. Inputs: height 36px, border 1px #1e293b, focus border #3b82f6 + ring.
Botão primário: bg #3b82f6, branco, height 36px, radius 8px, hover #2563eb.
Botão outline: bg transparente, border #1e293b, cor #f8fafc, hover bg #1e293b.
Botão ghost: bg transparente, cor #64748b, hover bg #1e293b.
Estilo de referência: shadcn/ui + Vercel Dashboard. Clean, minimal, profissional.

## TELA A CRIAR: Recuperar Senha

Crie a tela de recuperação de senha do SocialGenAI seguindo rigorosamente o design system acima.

Layout: idêntico ao da tela de Login — tela centralizada, sem sidebar, card 400px.

Conteúdo do card (de cima para baixo):
1. Ícone de envelope: círculo 48px, bg rgba(59,130,246,0.12), ícone de e-mail centralizado em #3b82f6. Centralizado.
2. Espaçamento 16px
3. Heading "Recuperar senha" — Geist 600, 22px, letter-spacing -0.02em, centralizado
4. Subtexto "Informe seu e-mail e enviaremos um link para redefinir sua senha" — Geist 400, 13px, #64748b, centralizado, max-width 300px
5. Espaçamento 24px
6. Campo: Label "E-mail cadastrado" + input tipo email, placeholder "seu@email.com"
7. Espaçamento 16px
8. Botão primário full-width "Enviar link de recuperação" — bg #3b82f6, branco, height 40px
9. Espaçamento 16px
10. Link "← Voltar para o login" — Geist 400 13px, #64748b, centralizado, hover #f8fafc

Estado de sucesso (mostrar como variação):
- Substituir o formulário por: ícone de check-circle verde (#22c55e), heading "E-mail enviado!", subtexto "Verifique sua caixa de entrada. O link expira em 30 minutos.", botão outline "Abrir app de e-mail" e link "Reenviar e-mail" em #3b82f6.

Não incluir: sidebar, topbar, navegação.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TELA 3 — REDEFINIR SENHA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## DESIGN SYSTEM (obrigatório — não alterar)

Nome do produto: SocialGenAI — Backoffice SaaS de Gestão de Redes Sociais com IA
Tema: Dark mode. Fundo da página: #020817. Cards/painéis: #0f172a. Muted/inputs: #1e293b.
Cor primária: #3b82f6 (azul). Hover: #2563eb. Subtle: rgba(59,130,246,0.12). Ring: rgba(59,130,246,0.25).
Texto principal: #f8fafc. Texto secundário / muted: #64748b.
Bordas: #1e293b. Destructive: #ef4444. Success: #22c55e. Warning: #f59e0b.
Fonte: Geist (sans) para tudo · Geist Mono para tokens e códigos.
Tipografia: headings Geist 700 letter-spacing -0.02em · labels Geist 500 13px · body Geist 400 14px.
Border-radius padrão: 8px. Inputs: height 36px, border 1px #1e293b, focus border #3b82f6 + ring.
Botão primário: bg #3b82f6, branco, height 36px, radius 8px, hover #2563eb.
Estilo de referência: shadcn/ui + Vercel Dashboard. Clean, minimal, profissional.

## TELA A CRIAR: Redefinir Senha (acessada via link do e-mail)

Crie a tela de redefinição de senha do SocialGenAI seguindo rigorosamente o design system acima.
Esta tela é acessada quando o usuário clica no link enviado por e-mail.

Layout: idêntico ao padrão — tela centralizada, sem sidebar, card 400px.

Conteúdo do card (de cima para baixo):
1. Logo mark do SocialGenAI: igual à tela de login. Centralizado.
2. Espaçamento 24px
3. Heading "Criar nova senha" — Geist 600, 22px, centralizado
4. Subtexto "Sua nova senha deve ter pelo menos 8 caracteres" — Geist 400, 13px, #64748b, centralizado
5. Espaçamento 24px
6. Campo: Label "Nova senha" + input password com ícone olho + indicador de força da senha abaixo (barra de progresso: fraca=vermelho, média=amarelo, forte=verde)
7. Espaçamento 12px
8. Campo: Label "Confirmar nova senha" + input password com ícone olho
9. Hint abaixo: "As senhas devem ser idênticas" — aparece em vermelho se não baterem
10. Espaçamento 16px
11. Botão primário full-width "Redefinir senha" — bg #3b82f6, height 40px

Checklist de requisitos de senha (abaixo do primeiro input):
- "• Mínimo 8 caracteres" — ícone check verde quando atendido, cinza quando não
- "• Pelo menos uma letra maiúscula"
- "• Pelo menos um número"

Estado de sucesso (variação):
- Ícone check-circle verde, heading "Senha redefinida!", subtexto "Sua senha foi alterada com sucesso.", botão primário "Ir para o login"

Estado de link expirado (variação):
- Ícone de alerta amarelo, heading "Link expirado", subtexto "Este link de recuperação expirou. Solicite um novo.", botão outline "Solicitar novo link"

Não incluir: sidebar, topbar, navegação.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TELA 4 — 2FA (AUTENTICAÇÃO EM DOIS FATORES)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## DESIGN SYSTEM (obrigatório — não alterar)

Nome do produto: SocialGenAI — Backoffice SaaS de Gestão de Redes Sociais com IA
Tema: Dark mode. Fundo da página: #020817. Cards/painéis: #0f172a. Muted/inputs: #1e293b.
Cor primária: #3b82f6 (azul). Hover: #2563eb. Subtle: rgba(59,130,246,0.12). Ring: rgba(59,130,246,0.25).
Texto principal: #f8fafc. Texto secundário / muted: #64748b.
Bordas: #1e293b. Destructive: #ef4444. Success: #22c55e. Warning: #f59e0b.
Fonte: Geist (sans) para tudo · Geist Mono para tokens e códigos.
Tipografia: headings Geist 700 letter-spacing -0.02em · labels Geist 500 13px · body Geist 400 14px.
Border-radius padrão: 8px.
Botão primário: bg #3b82f6, branco, height 36px, radius 8px, hover #2563eb.
Botão ghost: bg transparente, cor #64748b, hover bg #1e293b.
Estilo de referência: shadcn/ui + Vercel Dashboard. Clean, minimal, profissional.

## TELA A CRIAR: Verificação 2FA

Crie a tela de verificação de dois fatores do SocialGenAI seguindo rigorosamente o design system acima.
Esta tela aparece após o login bem-sucedido, quando o usuário tem 2FA habilitado.

Layout: idêntico ao padrão — tela centralizada, sem sidebar, card 400px.

Conteúdo do card (de cima para baixo):
1. Ícone de escudo: círculo 48px, bg rgba(59,130,246,0.12), ícone de shield em #3b82f6. Centralizado.
2. Espaçamento 16px
3. Heading "Verificação em duas etapas" — Geist 600, 20px, centralizado
4. Subtexto "Enviamos um código de 6 dígitos para j***@empresa.com" — Geist 400, 13px, #64748b, centralizado
5. Espaçamento 24px
6. Input de código OTP: 6 campos individuais separados (cada campo: 44×52px, bg #1e293b, border #1e293b, border-radius 8px, Geist Mono 600 20px centralizado, focus border #3b82f6 + ring). Os campos devem estar em linha, espaçados com gap 8px, centralizados.
7. Espaçamento 8px
8. Hint: "O código expira em 10:00" com contador regressivo em #3b82f6, centralizado
9. Espaçamento 16px
10. Botão primário full-width "Verificar código" — bg #3b82f6, height 40px
11. Espaçamento 16px
12. Link "Não recebeu o código? Reenviar" — Geist 400 13px, #64748b. "Reenviar" em #3b82f6. Centralizado.
13. Espaçamento 8px
14. Link "← Sair e voltar ao login" — Geist 400 12px, #64748b, centralizado

Estados a mostrar (variações):
- Código incorreto: borda vermelha em todos os 6 campos + mensagem "Código inválido. Tente novamente." em #ef4444
- Verificado com sucesso: check-circle verde animado, texto "Autenticado! Redirecionando..." (loading sutil)
- Reenvio disponível: link "Reenviar" ativo após contador zerar

Não incluir: sidebar, topbar, navegação.


==========================================================
DICA DE USO NO STITCH
==========================================================

1. Abra ui.stitch.google.com
2. Inicie uma nova sessão para CADA tela (não misture telas na mesma sessão)
3. Cole o prompt completo de uma tela (Design System + instrução)
4. Se o resultado estiver bom, exporte o HTML/CSS
5. Para ajustes, use prompts de refinamento dentro da mesma sessão:
   - "Aumente o espaçamento entre os campos"
   - "Deixe o botão com width 100%"
   - "Adicione o estado de erro ao input de e-mail"
