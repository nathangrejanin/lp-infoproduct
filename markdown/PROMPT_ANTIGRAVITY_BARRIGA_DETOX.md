# PROMPT DEFINITIVO — LANDING PAGE DE UPSELL
## Produto: Barriga Detox | Dra. Graciela Morgado

---

## CONTEXTO GERAL

Você é um especialista em design de alta conversão para infoprodutos de saúde.
Sua tarefa é construir uma **Página de Upsell (OTO — One Time Offer)** completa, 
production-grade, em **HTML + CSS + JS em arquivo único**, totalmente pronto para 
importar no **WordPress via Elementor (widget HTML personalizado)** ou colar em 
qualquer página builder.

O produto é o **Barriga Detox**, programa de 21 dias da **Dra. Graciela Morgado**, 
médica ginecologista e especialista em saúde integrativa e funcional.

O público é **feminino, 28–55 anos**, que já comprou um produto anterior (SOS Barriga) 
e está sendo impactada por esta oferta exclusiva de upsell.

A página de referência de estrutura e comportamento é:
`https://ia.drcarloslopes.com.br/obrigado-workshopgpt`
(observe como ela usa VSL no topo, urgência real, entregáveis com imagens e CTA duplo)

---

## IDENTIDADE VISUAL — SIGA ESTRITAMENTE

### Paleta de cores

| Token            | Hex       | Uso                                          |
|------------------|-----------|----------------------------------------------|
| `--verde-floresta` | `#2D4A3E` | Cor primária, fundos de seção, headers       |
| `--verde-menta`    | `#6BBF94` | Ícones, destaques, hovers                    |
| `--verde-agua`     | `#A8D8C0` | Badges, backgrounds suaves, bordas           |
| `--verde-claro`    | `#E1F5EE` | Backgrounds de cards e listas                |
| `--dourado`        | `#C8A96E` | CTA principal, divisores, elemento premium   |
| `--dourado-claro`  | `#F0E4C8` | Background de badges de preço e urgência     |
| `--areia`          | `#F9F6F0` | Background geral da página                   |
| `--areia-escura`   | `#F0EAD6` | Backgrounds alternativos, cards              |
| `--marrom`         | `#4A3728` | Texto principal, títulos secundários         |
| `--marrom-medio`   | `#7A6A5A` | Texto de apoio, subtítulos                   |
| `--marrom-claro`   | `#9A8A7A` | Labels, captions, rodapés                    |
| `--roxo`           | `#534AB7` | Fase 2, badges de urgência especiais         |
| `--roxo-claro`     | `#EEEDFE` | Background de badges roxos                   |

### Tipografia

| Fonte              | Peso       | Uso                                      |
|--------------------|------------|------------------------------------------|
| Playfair Display   | 700, 600   | Títulos H1, H2, quotes                   |
| Playfair Display   | Italic 400 | Subtítulos elegantes, destaques em itálico |
| DM Sans            | 300, 400   | Corpo de texto, parágrafos               |
| DM Sans            | 500, 600   | Botões, labels, UI, badges               |

Carregar via Google Fonts:
```
https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,400;1,600&family=DM+Sans:wght@300;400;500;600&display=swap
```

### Logo / Ícone da marca

O símbolo da marca é uma **folha estilizada** dentro de um **círculo verde-floresta** 
(`#2D4A3E`), com nervuras em verde-menta (`#6BBF94`) e uma gota na ponta em 
verde-água (`#A8D8C0`). Reproduza este SVG sempre que precisar do ícone:

```svg
<svg width="48" height="52" viewBox="0 0 48 52" fill="none" xmlns="http://www.w3.org/2000/svg">
  <circle cx="24" cy="24" r="24" fill="#2D4A3E"/>
  <path d="M24 6 C33 10, 38 17, 37 26 C36 35, 30 40, 24 41 C18 40, 12 35, 11 26 C10 17, 15 10, 24 6 Z" fill="#6BBF94"/>
  <line x1="24" y1="9" x2="24" y2="38" stroke="#2D4A3E" stroke-width="2" stroke-linecap="round"/>
  <line x1="24" y1="17" x2="17" y2="22" stroke="#2D4A3E" stroke-width="1.5" stroke-linecap="round" opacity="0.7"/>
  <line x1="24" y1="17" x2="31" y2="22" stroke="#2D4A3E" stroke-width="1.5" stroke-linecap="round" opacity="0.7"/>
  <line x1="24" y1="27" x2="15" y2="32" stroke="#2D4A3E" stroke-width="1.5" stroke-linecap="round" opacity="0.7"/>
  <line x1="24" y1="27" x2="33" y2="32" stroke="#2D4A3E" stroke-width="1.5" stroke-linecap="round" opacity="0.7"/>
  <ellipse cx="24" cy="46" rx="4" ry="5.5" fill="#A8D8C0"/>
</svg>
```

### Logotipo completo (texto)

```
[ícone acima] + "Barriga" (Playfair Display 700) + linha dourada + "DETOX" (DM Sans 300, letter-spacing 8px) + "PROGRAMA 21 DIAS" (DM Sans 500, letter-spacing 3px, tamanho 10px)
```

---

## ESTRUTURA DA PÁGINA — COPY FINAL (NÃO ALTERAR)

> ⚠️ **ATENÇÃO: A copy abaixo é definitiva. Não reescreva, não parafraseie, não "melhore" nenhuma linha.
> Copie exatamente como está. Alterações só serão feitas pelo cliente em etapas posteriores.**

---

### BARRA TOPO (Urgência — sticky, sempre visível)

```
⚠️  Atenção: esta oferta fecha quando você sair desta página. Não atualize.
```

Estilo: fundo `#2D4A3E`, texto `#F0EAD6`, fonte DM Sans 500, 13px, letter-spacing 1px.
Deve ser `position: sticky; top: 0; z-index: 9999`.

---

### DOBRA 1 — VSL (Video Sales Letter)

**TÍTULO (H1):**
```
Não feche esta página antes de saber disso.
```

**SUBTÍTULO:**
```
Você não terá outra chance igual a essa.
Assista a este vídeo de 2 minutos da Dra. Graciela e entenda.
```

**ELEMENTO VIDEO:**
- Área de vídeo embed — placeholder com `aspect-ratio: 16/9`, fundo `#1a1a1a`, 
  com ícone de play centralizado e texto "Seu vídeo já começou — Clique para ouvir"
- Abaixo do vídeo, discreto: ícone de som com animação de pulso suave
- O cliente irá substituir o placeholder pelo embed real (Vturb, Pandavideo, YouTube, etc.)
- Envolva o player em um `div` com `id="video-container"` para facilitar a troca

**BOTÕES CTA (duplos, lado a lado no desktop, empilhados no mobile):**

Botão 1 — Principal:
```
QUERO APROVEITAR
```
Estilo: `background: #C8A96E`, `color: #2D4A3E`, `font-weight: 600`, border-radius 50px, padding 16px 48px, font-size 16px, sombra leve, animação de pulso suave (`animation: pulse 2s infinite`).

Botão 2 — Recusa:
```
VOU RECUSAR
```
Estilo: `background: transparent`, `color: #9A8A7A`, `border: 1px solid #D4C8B0`, border-radius 50px, padding 14px 32px, font-size 13px. Sem destaque. Ao clicar, rolar suavemente até a âncora `#recusa` no final da página (não redirecionar).

---

### DOBRA 2 — RESUMO DO PRODUTO

Fundo: `#2D4A3E` (escuro)
Texto claro sobre fundo escuro.

**TÍTULO (H2):**
```
21 dias de detox para você desinchar de vez sua barriga e intestino.
```

**PARÁGRAFO:**
```
Você já passou por isso antes: melhora, relaxa um pouco, e a barriga volta. O SOS Barriga vai te ajudar a interromper essa crise, mas ela vai voltar se o seu intestino continuar inflamado e sem você saber o que te faz mal de verdade.

No Barriga Detox, em 21 dias você vai identificar gatilhos pessoais, reorganizar a microbiota e construir uma rotina que o seu corpo consegue manter. Essa oferta fecha quando você sair dessa página, e essa condição especial existe porque você acabou de provar que quer mudar de verdade.
```

**SLOT DE FOTO DA DRA. GRACIELA (autoridade):**
```html
<!-- FOTO DA DRA. GRACIELA — substituir src pelo caminho da imagem real -->
<img src="PLACEHOLDER_FOTO_DRA_GRACIELA.jpg" alt="Dra. Graciela Morgado" />
```
- Estilo: foto em círculo ou recorte orgânico, bordas em `#C8A96E` (dourado), 
  com mini badge abaixo: "Dra. Graciela Morgado · Médica Ginecologista"
- Deixar um comentário `<!-- TROCAR IMAGEM AQUI -->` no HTML

---

### DOBRA 3 — ENTREGÁVEIS (3 itens)

Fundo: `#F9F6F0` (areia claro)
Layout: cada entregável em linha (imagem à esquerda, texto à direita no desktop; 
imagem acima, texto abaixo no mobile). Alternar lado da imagem a cada item (esquerda, direita, esquerda).

---

#### ENTREGÁVEL 1

**IMAGEM:** Print/mockup da capa do ebook Barriga Detox

```html
<!-- IMAGEM DO EBOOK — usar capa ou página interna como "gostinho" -->
<!-- TROCAR: substituir src pelo arquivo da capa do ebook ou mockup 3D -->
<img src="PLACEHOLDER_CAPA_EBOOK.jpg" alt="Capa do Barriga Detox" />
```

> **Instrução de imagem para o cliente:**
> Use a **capa do ebook** ou uma **página interna de destaque** (ex: a página de boas-vindas ou a tabela de Bristol) 
> apresentada como mockup em dispositivo (iPad/tablet inclinado ou folha com sombra).
> Objetivo: dar um "gostinho" do conteúdo sem revelar tudo.

**TÍTULO DO ENTREGÁVEL:**
```
Manual Guiado para o Plano Detox da Barriga
```

**TEXTO:**
```
Você recebe, com acesso imediato, 30 conteúdos exclusivos organizados dia a dia para desinchar o intestino, eliminar os gatilhos que ninguém te contou e manter o resultado sem esforço.

Linguagem simples, aplicação rápida e um resultado que você sente antes de terminar a primeira semana.
```

---

#### ENTREGÁVEL 2

**IMAGEM:** Mockup do Planner imprimível

```html
<!-- IMAGEM DO PLANNER — usar foto real ou mockup de folha impressa -->
<!-- TROCAR: substituir src pelo arquivo do planner ou mockup -->
<img src="PLACEHOLDER_PLANNER.jpg" alt="Planner Detox 21 Dias" />
```

> **Instrução de imagem para o cliente:**
> Foto do Planner impresso, dobrado ou fixado na geladeira.
> Pode ser um mockup de folha A4 com as 3 fases visíveis.

**TÍTULO DO ENTREGÁVEL:**
```
Planner Detox: Os 21 Dias Guiados
```

**TEXTO:**
```
Um material para imprimir, colar na geladeira e seguir sem precisar pensar.

Cada dia das 3 semanas já está organizado para você: o que priorizar, o que evitar e o pequeno ritual do dia — tudo em uma folha.
```

---

#### ENTREGÁVEL 3

**IMAGEM:** Logo do produto com símbolo do infinito

```html
<!-- IMAGEM DO ACESSO VITALÍCIO — usar logo + ícone infinito -->
<!-- TROCAR: substituir src pelo arquivo da logo com o símbolo ∞ -->
<img src="PLACEHOLDER_LOGO_VITALICIO.jpg" alt="Acesso Vitalício Barriga Detox" />
```

> **Instrução de imagem para o cliente:**
> Logo da marca (folha + "Barriga DETOX") com um símbolo de infinito (∞) abaixo ou integrado.
> Pode ser a logo sobre fundo `#2D4A3E` com o símbolo ∞ em dourado `#C8A96E`.

**TÍTULO DO ENTREGÁVEL:**
```
Acesso Vitalício ao Plano Detox da Barriga
```

**TEXTO:**
```
Uma vez dentro, você fica para sempre. Toda atualização, todo conteúdo novo e cada protocolo que a Dra. Graciela adicionar ao plano entra direto na sua conta, sem pagar nada a mais, sem prazo para expirar.

Porque o seu intestino vai mudar, a sua rotina vai mudar, e o plano precisa acompanhar você em cada fase.
```

---

### DOBRA 4 — ANCORAGEM DE PREÇO + CTA FINAL

Fundo: `#2D4A3E` (escuro), centralizado.

**LINHA DE PREÇO RISCADO:**
```
Fora desta página, tudo isso custa R$597…
```
Estilo: DM Sans 400, 16px, cor `#A8D8C0`, com `text-decoration: line-through` em `R$597`.

**HEADLINE DE OFERTA (H2):**
```
Mas aqui nesta página você consegue acesso vitalício por apenas R$297.
```
Estilo: Playfair Display 700, grande, cor `#F0EAD6`. Destacar "R$297" em `#C8A96E` (dourado), tamanho maior.

**URGÊNCIA:**
```
Depois de sair dessa página você não terá acesso a esse preço novamente.
```
Estilo: DM Sans 400, 14px, cor `rgba(240,234,214,0.7)`.

**BOTÕES CTA (mesmos da Dobra 1, mesmo estilo):**
```
[QUERO APROVEITAR] | [VOU RECUSAR]
```

---

### DOBRA 5 — AVISO IMPORTANTE (Urgência final — âncora `id="recusa"`)

Estilo: card com fundo `#1C3530` (verde bem escuro), borda `1px solid #C8A96E`, border-radius 16px.
Dois blocos lado a lado no desktop:

**Bloco esquerdo — ícone + label:**
```
[ícone de alerta / relógio]
Aviso importante
```
Fundo do ícone: círculo `#2D4A3E`, ícone dourado.

**Bloco direito — texto:**
```
As vagas para o Barriga Detox são verdadeiramente limitadas.

Tornando-se aluna você terá acesso a uma sessão de mentoria em grupo com a Dra. Graciela, onde garante que todas consigam ser atendidas — as vagas são limitadas.

Não deixe de tomar a sua decisão agora para ter o acompanhamento de perto por algumas horas.
```

**Botão final (único, centralizado):**
```
QUERO APROVEITAR
```
Mesmo estilo dourado dos CTAs anteriores.

---

### RODAPÉ

Fundo: `#1C3530`
Texto: `rgba(240,234,214,0.5)`, DM Sans 400, 12px, centralizado.

```
© 2025 Barriga Detox · Dra. Graciela Morgado · Todos os direitos reservados
[Links: Política de Privacidade | Termos de Uso]
```

---

## COMPORTAMENTOS / UX OBRIGATÓRIOS

### Scroll suave
- Todo link âncora deve usar `scroll-behavior: smooth` no `html`.

### Botão "VOU RECUSAR"
- Ao clicar em qualquer botão "VOU RECUSAR", fazer scroll suave até `#recusa`.
- **Não redirecionar para outra página.**
- Não usar `href` externo neste botão.

### Animação do botão CTA principal
```css
@keyframes pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(200, 169, 110, 0.5); }
  50%       { box-shadow: 0 0 0 12px rgba(200, 169, 110, 0); }
}
.btn-cta-principal {
  animation: pulse 2s infinite;
}
```

### Entrada das seções (Intersection Observer)
- Cada `.dobra` deve entrar com `opacity: 0; transform: translateY(24px)` e 
  transitar para `opacity: 1; transform: translateY(0)` ao entrar na viewport.
- Duração: `0.6s ease`, com `delay` de `0.1s` entre elementos internos.

### Video placeholder
- Bloco com `id="video-container"` e `aspect-ratio: 16/9`
- Fundo `#1a1a1a`
- Ícone de play SVG branco centralizado (40px)
- Texto abaixo: "Seu vídeo já começou" (branco, DM Sans 500, 14px)
- Ícone de som com animação de pisca-pisca suave abaixo
- Comentário HTML: `<!-- EMBED DO VÍDEO — substituir todo este bloco pelo embed do player (Vturb, Pandavideo, YouTube, etc.) -->`

### Responsividade
- **Mobile-first**. Breakpoint principal: `768px`.
- Em mobile:
  - Todos os botões duplos viram coluna (flex-direction: column, gap: 12px)
  - Entregáveis: imagem sempre acima do texto
  - Logotipo simplificado (apenas ícone + "Barriga DETOX")
  - Padding lateral: mínimo 20px

---

## ESTRUTURA DE ARQUIVOS E WORDPRESS/ELEMENTOR

### Arquivo entregável
**Um único arquivo `.html`** com CSS e JS inline (dentro de `<style>` e `<script>`).
Sem dependências externas além do Google Fonts CDN.

### Como usar no WordPress/Elementor
Adicionar no HTML do arquivo a seguinte instrução em comentário no topo:

```html
<!--
  ══════════════════════════════════════════════════
  BARRIGA DETOX — PÁGINA DE UPSELL
  ══════════════════════════════════════════════════

  COMO USAR NO WORDPRESS / ELEMENTOR:
  
  OPÇÃO A — Elementor (recomendado):
  1. Crie uma nova página no WordPress (template: "Canvas" ou "Elementor Full Width")
  2. Edite com Elementor
  3. Arraste o widget "HTML" para a página
  4. Cole TODO o conteúdo entre as tags <body>…</body> deste arquivo
  5. A tag <style> pode ir em: Elementor > Configurações do site > CSS Customizado
     OU manter inline no próprio widget HTML (ambos funcionam)
  6. Salve e visualize

  OPÇÃO B — Página customizada WordPress:
  1. Instale o plugin "WPCode" ou "Insert Headers and Footers"
  2. Cole o arquivo inteiro em uma página com template em branco
  
  IMAGENS — TROCAR ANTES DE PUBLICAR:
  Busque os comentários <!-- TROCAR: ... --> no HTML para localizar cada imagem.
  São 4 imagens para substituir:
    1. PLACEHOLDER_FOTO_DRA_GRACIELA.jpg  → foto da Dra. Graciela (autoridade)
    2. PLACEHOLDER_CAPA_EBOOK.jpg         → capa ou página interna do ebook
    3. PLACEHOLDER_PLANNER.jpg            → foto/mockup do planner impresso
    4. PLACEHOLDER_LOGO_VITALICIO.jpg     → logo com símbolo do infinito

  VÍDEO — TROCAR ANTES DE PUBLICAR:
  Busque o comentário <!-- EMBED DO VÍDEO --> e substitua pelo embed do seu player.
  ══════════════════════════════════════════════════
-->
```

---

## CHECKLIST DE QUALIDADE (verificar antes de entregar)

- [ ] Barra sticky de urgência visível no topo em todos os breakpoints
- [ ] Fonte Playfair Display carregando corretamente nos títulos
- [ ] Botão "VOU RECUSAR" rola até `#recusa`, não redireciona
- [ ] Botão CTA dourado com animação de pulse ativa
- [ ] Seções entram com fade+slide ao fazer scroll
- [ ] Video placeholder com `id="video-container"` presente e funcionando
- [ ] Todos os 4 `<!-- TROCAR -->` comentários de imagem presentes no HTML
- [ ] Comentário `<!-- EMBED DO VÍDEO -->` presente
- [ ] Página responsiva em 375px (iPhone SE) e 768px (tablet)
- [ ] Copy de todas as dobras exatamente igual à especificada neste documento
- [ ] Nenhuma cor, fonte ou componente fora da paleta e tipografia definidas
- [ ] Arquivo único `.html` sem dependências locais externas
- [ ] Instruções de WordPress/Elementor no comentário do topo do arquivo

---

## REFERÊNCIA VISUAL ADICIONAL

Analise a estrutura da página `https://ia.drcarloslopes.com.br/obrigado-workshopgpt` como referência de:
- Hierarquia visual (VSL no topo, benefícios, preço, urgência)
- Ritmo das dobras (dark → light → dark → light)
- Estilo dos entregáveis (imagem + texto lado a lado)
- Tom da urgência (real, sem alarme, mas firme)

**Mas substitua completamente** a identidade visual (cores escuras/azuis do Dr. Carlos Lopes) 
pela identidade do **Barriga Detox** descrita neste documento (verdes naturais, dourado, areia).

---

## NOTAS FINAIS PARA O DESIGNER/DESENVOLVEDOR

1. **Não inventar copy.** Toda palavra de texto visível ao usuário está neste documento. Use exatamente.
2. **Não usar cores fora da paleta.** Nem gradientes purple, nem azuis, nem cinzas genéricos.
3. **Não usar Inter, Roboto ou Arial.** Apenas Playfair Display + DM Sans.
4. **Imagens são placeholders.** O cliente substituirá. Mantenha proporções e `alt` descritivos.
5. **O código precisa ser limpo.** Comentários de seção (`/* ── DOBRA 1 ── */`) obrigatórios no CSS.
6. **Mobile é prioridade.** O público-alvo acessa majoritariamente via smartphone.
7. **Performance.** Sem bibliotecas pesadas (jQuery, Bootstrap). Apenas Vanilla JS.

---

*Documento gerado para: Dra. Graciela Morgado — Barriga Detox*
*Versão: 1.0 — Copy definitiva*
