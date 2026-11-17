---
name: tipografia-e-cor
description: Use ao escolher ou revisar fontes, escala tipográfica, altura de linha, carregamento de webfonts, paleta de cores, contraste, cores de feedback, tema escuro ou ícones. Baseado em UX e Usabilidade (Caelum), HTML5 e CSS3 e Introdução e boas práticas em UX Design.
---

# Tipografia e cor

Texto é a maior parte de qualquer interface. Se a tipografia está boa e as cores comunicam com clareza, metade do design está resolvida.

## Tipografia

### Escolha
- **Uma família** para a interface (duas no máximo: uma para títulos, uma para texto). Fontes do sistema (`system-ui`) são rápidas e familiares; use webfont quando a marca exigir.
- Prefira fontes com boa altura-x, números tabulares (`font-variant-numeric: tabular-nums` em tabelas e valores) e suporte a acentos do português.
- Sem serifa tende a funcionar melhor em telas pequenas e interfaces; serifa funciona em leitura longa com bom tamanho.

### Escala
- Base de **16 px** (`1rem`) para texto; nunca abaixo de 14 px em conteúdo, nem 16 px em `input` no celular (o iOS dá zoom).
- Escala modular (razão 1.2 a 1.333): 12, 14, 16, 20, 24, 32, 40. Defina como tokens.
- Tamanho fluido com `clamp()`: `font-size: clamp(1.5rem, 1.2rem + 1.5vw, 2.25rem)`. Sempre com `rem` na fórmula, para respeitar o zoom do usuário.
- Altura de linha: 1.4 a 1.6 para texto; 1.1 a 1.3 para títulos. Medida de 45 a 75 caracteres.
- Hierarquia por **tamanho e peso**, não por cor clara nem por CAIXA ALTA em parágrafos.

### Carregamento
- `@font-face` com `font-display: swap` (ou `optional` para fontes não essenciais) e `woff2`.
- Pré-carregue só a fonte do texto principal (`<link rel="preload" as="font" crossorigin>`).
- Faça subset (latin + latin-ext) e use fonte variável quando precisar de vários pesos.
- Ajuste `size-adjust`/`ascent-override` na fonte de fallback para evitar salto de layout.
- **Ícones**: SVG inline ou sprite, não fonte de ícones (leitor de tela lê o caractere, falha de carga vira quadrado). Ícone sozinho precisa de nome acessível; ícone decorativo leva `aria-hidden="true"`.

## Cor

### Construindo a paleta
1. Comece pela **função**: ação primária, texto, superfície, borda, feedback (sucesso, alerta, erro, informação), foco.
2. Gere rampas de 10 a 12 tons por matiz em **OKLCH** (ou HSL), variando a luminosidade de forma regular. OKLCH mantém a luminosidade percebida estável entre matizes.
3. Harmonias da teoria das cores (análoga, complementar, tríade) ajudam a escolher matizes da marca; ferramentas como Adobe Color aceleram a exploração. A regra 60-30-10 (dominante, secundária, destaque) evita excesso.
4. Uma única cor para "clique aqui". Se tudo é colorido, nada se destaca.

### Contraste (WCAG 2.2 AA)
- Texto normal: **4.5:1**. Texto grande (≥ 24 px, ou ≥ 18,66 px em negrito): **3:1**.
- Componentes e gráficos (borda de campo, ícone, foco): **3:1** contra o fundo vizinho.
- Placeholder e texto desabilitado também são lidos: placeholder não substitui rótulo.
- Valide cada par semântico do tema claro **e** do escuro. Automatize no teste de tokens.

### Nunca só a cor
Erro em vermelho também tem ícone e texto; gráfico tem padrão ou rótulo; link no meio do texto tem sublinhado. Cerca de 8% dos homens têm alguma deficiência na percepção de cores. Simule protanopia e deuteranopia no DevTools.

### Tema escuro
- Não inverta: use superfícies cinza-escuro (não preto puro) e reduza a saturação das cores de destaque.
- Elevação no escuro se mostra clareando a superfície, não com sombra.
- Respeite `prefers-color-scheme` e ofereça escolha manual persistida.
- Considere `prefers-contrast: more` e `forced-colors: active` (modo de alto contraste do Windows): use `currentColor` e `CanvasText` onde fizer sentido.

## Checklist

- [ ] Escala tipográfica e paleta definidas como tokens.
- [ ] Todos os pares texto/fundo passam 4.5:1 (ou 3:1 em texto grande).
- [ ] Zoom de 200% sem cortar texto; nada em `px` fixo que impeça o zoom.
- [ ] Nenhuma informação transmitida só por cor.
- [ ] Webfont com `font-display` e fallback ajustado.
- [ ] Tema escuro revisado tela a tela.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 9.5 (tipografia em telas móveis) e 10.3–10.4 (teoria das cores e escolha de paleta).
- *HTML5 e CSS3* (Casa do Código). Cap. 5.1–5.3 (`@font-face`, serviços de fontes, ícones) e 5.5 (rgba e gradientes).
- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 5.8 (personalidade da marca).

Skills relacionadas: `design-system-tokens`, `acessibilidade-web`, `layout-e-grid`.
