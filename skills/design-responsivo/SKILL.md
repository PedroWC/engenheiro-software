---
name: design-responsivo
description: Use ao tornar uma interface adaptável a celular, tablet e desktop (mobile-first, viewport, breakpoints por conteúdo, imagens responsivas, telas de alta densidade, toque e gestos, zonas do polegar, navegação mobile, progressive enhancement). Baseado em Web Design Responsivo, A Web Mobile e UX e Usabilidade (Caelum).
---

# Design responsivo e mobile

Uma única web para todos os dispositivos. O tripé original continua valendo: **grade fluida, imagens flexíveis e media queries**, hoje somados a container queries, unidades de viewport dinâmicas e imagens com `srcset`.

## Estratégia

- **Mobile-first**: comece pela tela pequena, onde só cabe o essencial. Isso força a priorizar conteúdo e entrega o CSS mais leve para o aparelho mais fraco. As media queries vão com `min-width`.
- **Conteúdo é rei**: o mesmo conteúdo em todos os tamanhos, reorganizado; esconder metade no celular é dizer que metade não importava.
- **Progressive enhancement**: HTML funcional → CSS → JavaScript. Detecte recursos (`@supports`, `'serviceWorker' in navigator`), não navegadores.
- App nativo, PWA ou web responsiva? Decida pelo acesso a recursos do aparelho, distribuição e orçamento (skill `pwa-e-performance-percebida`).

## Viewport e zoom

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Nunca `user-scalable=no` nem `maximum-scale=1`: bloquear o zoom exclui quem enxerga pouco. Em telas com recorte, use `viewport-fit=cover` com `env(safe-area-inset-*)`.

## Breakpoints

- **Pelo conteúdo, não por aparelho**: aumente a janela até o layout "quebrar" e ali crie o ponto. Em `em`/`rem`, para acompanhar o zoom.
- Poucos pontos globais (ex.: 40em, 64em, 80em) como tokens; ajustes finos por **container query** no componente.
- Consultas além da largura: `(hover: hover)`, `(pointer: coarse)`, `(orientation)`, `(prefers-reduced-motion)`, `(prefers-color-scheme)`.

## Imagens e mídia

- `img { max-inline-size: 100%; block-size: auto; }` e `aspect-ratio` ou `width`/`height` para reservar espaço.
- **Resolução** diferente: `srcset` com descritores `w` + `sizes`. **Recorte** diferente (direção de arte): `<picture>` com `<source media>`.
- Formatos: AVIF/WebP com fallback; SVG para ícones e ilustrações; PNG só para transparência sem alternativa.
- Telas retina: a densidade (`devicePixelRatio`) é tratada pelo `srcset`; não sirva imagem 3x para todo mundo.
- `loading="lazy"` abaixo da dobra; `fetchpriority="high"` na imagem principal (LCP).
- Vídeo e iframe: contêiner com `aspect-ratio: 16 / 9`.

## Toque, gestos e ergonomia

- **Lei de Fitts**: quanto maior e mais perto, mais rápido de acertar. Alvos de pelo menos 44×44 px com 8 px entre eles.
- **Lei de Hick**: mais opções, decisão mais lenta. No celular, menos itens por tela.
- **Zonas do polegar**: ações frequentes na parte de baixo e no centro (barra inferior, botão flutuante); ações destrutivas longe do alcance fácil.
- Não existe hover no toque: nada importante pode depender dele. Use `(hover: hover)` para enriquecer, nunca para revelar o essencial.
- Gestos (deslizar, pinçar, puxar para atualizar) sempre com alternativa visível; use Pointer Events, não só Touch Events; `touch-action` para evitar conflito com a rolagem.
- Teclado virtual: `type` e `inputmode` corretos (`email`, `tel`, `numeric`, `decimal`, `search`) e `enterkeyhint`.

## Navegação mobile

Padrões e quando usar:

| Padrão | Bom para |
|---|---|
| Barra inferior (3 a 5 destinos) | Apps com poucas seções principais e uso frequente |
| Menu "hambúrguer" | Muitas seções de uso eventual; esconde a navegação, então meça |
| Menu no rodapé com âncora | Sites de conteúdo sem JS |
| Abas roláveis | Categorias de mesmo nível |
| Prioridade+ ("mais") | Mostra o que cabe e agrupa o resto |

## Formulários e tabelas no celular

- Uma coluna, rótulo acima do campo, campos com largura total.
- Tabelas: rolagem horizontal **dentro** de um contêiner com foco e rótulo, ou transforme linhas em cards com `data-label`.

## Teste

- DevTools em modo dispositivo para começar; **aparelho real** para decidir (desempenho, toque, teclado). Teste um Android de entrada.
- Matriz mínima: 320, 375, 768, 1024, 1440 px; retrato e paisagem; zoom 200%.
- Playwright com `devices['Pixel 7']` e `devices['iPhone 14']` nos fluxos críticos.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Web Design Responsivo* (Casa do Código). Cap. 2 (a trinca tecnológica), 3 (layout fluido e viewport), 4 (imagens flexíveis e alta resolução), 5 (media queries e breakpoints) e 6 (mobile-first e padrões de navegação).
- *A Web Mobile* (Casa do Código). Cap. 3 (app ou web), 6 (mobile-first), 10–15 (viewport, pixels, zoom, media queries pelo conteúdo, retina), 17–20 (progressive enhancement, RESS, imagens responsivas, carregamento condicional), 21–23 (gestos e UX de toque) e 24–26 (formulários mobile).
- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 9 (Lei de Fitts, Lei de Hick, thumb zones).

Skills relacionadas: `layout-e-grid`, `pwa-e-performance-percebida`, `acessibilidade-web`, `formularios-e-microtextos`.
