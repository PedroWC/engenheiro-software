---
name: layout-e-grid
description: Use ao montar ou revisar o layout de uma página ou componente (box model, fluxo, Flexbox, CSS Grid, container queries, espaçamento, alinhamento, hierarquia visual, composição C.R.A.P.) ou quando algo "não alinha", estoura ou pula. Baseado em HTML5 e CSS3, Web Design Responsivo e UX e Usabilidade (Caelum).
---

# Layout e grid

Um bom layout faz duas coisas: deixa claro **o que é mais importante** e **o que pertence a quê**. A técnica (Flexbox, Grid) vem depois da composição.

## Composição primeiro: C.R.A.P.

- **Contraste**: o que é diferente deve parecer *muito* diferente (tamanho, peso, cor). Diferença tímida parece erro.
- **Repetição**: mesmos estilos para a mesma função em toda a interface; é o que cria identidade.
- **Alinhamento**: todo elemento se alinha a algo; uma grade invisível organiza a leitura.
- **Proximidade**: itens relacionados ficam perto; grupos diferentes ficam separados. O espaço é o divisor mais barato (antes de borda ou caixa).

Junte isso a **hierarquia**: um único foco principal por tela, leitura em F ou Z para páginas de texto e conteúdo em pequenas doses (revelação progressiva).

## Fundamentos que evitam 80% dos bugs

- `box-sizing: border-box` global; o box model conta padding e borda dentro da largura.
- Margens verticais colapsam entre irmãos; prefira `gap` ou um objeto de pilha a margens soltas.
- `position: absolute` só para sobreposição (badge, tooltip); nunca para montar a página.
- Floats e clearfix são legado: use-os só para texto contornando imagem.
- Nunca fixe altura de contêiner com texto; deixe o conteúdo definir.
- `min-width: 0` em item flex/grid que contém texto longo, para ele poder encolher.

## Flexbox ou Grid?

| Situação | Ferramenta |
|---|---|
| Uma dimensão (barra de ferramentas, lista de tags, botão com ícone) | **Flexbox** |
| Duas dimensões (página, galeria, formulário em colunas, dashboard) | **Grid** |
| O conteúdo define o tamanho | Flexbox (`flex: 1 1 auto`, `flex-wrap`) |
| O layout define o tamanho | Grid (`grid-template-columns`) |

Padrões úteis:

```css
/* Pilha vertical com espaçamento de token */
.o-stack { display: flex; flex-direction: column; gap: var(--space-stack, var(--space-4)); }

/* Grade responsiva sem media query */
.o-grid { display: grid; gap: var(--space-6);
  grid-template-columns: repeat(auto-fill, minmax(min(16rem, 100%), 1fr)); }

/* Layout de aplicação com áreas nomeadas */
.l-app { display: grid; min-height: 100dvh;
  grid-template: "header header" auto "nav main" 1fr / minmax(12rem, 16rem) 1fr; }
@media (max-width: 48rem) { .l-app { grid-template: "header" auto "main" 1fr / 1fr; } }

/* Componente que se adapta ao contêiner, não à tela */
.c-card-wrapper { container-type: inline-size; }
@container (min-width: 30rem) { .c-card { display: grid; grid-template-columns: 10rem 1fr; } }
```

Os "objetos de layout" (pilha, cluster, grade, barra lateral, centro) não têm cor nem borda: são a estrutura do OOCSS. Componentes de pele ficam dentro deles.

## Grade e medidas

- Grade de **12 colunas** para páginas de conteúdo; de **4** no celular. A grade é guia, não prisão.
- Espaçamento sempre da escala de tokens (base 4/8). Espaço interno ≤ espaço externo do grupo (proximidade).
- Largura de leitura de 45 a 75 caracteres (`max-inline-size: 65ch`).
- Unidades: `rem` para tipografia e espaçamento, `%`/`fr` para colunas, `ch` para medida de texto, `dvh` em vez de `vh` em celular. A "fórmula do layout fluido" (alvo ÷ contexto = resultado) é o raciocínio por trás de `fr` e `%`.
- Use **propriedades lógicas** (`margin-inline`, `padding-block`) para suportar idiomas da direita para a esquerda sem retrabalho.

## Estabilidade visual

- Reserve espaço de imagem e vídeo com `width`/`height` ou `aspect-ratio` (evita CLS).
- Skeletons do mesmo tamanho do conteúdo final.
- Nada de inserir banner acima do conteúdo depois que ele aparece.

## Checklist

- [ ] Um foco principal por tela; hierarquia legível em escala de cinza.
- [ ] Espaçamentos vêm da escala; grupos separados por espaço, não por caixa.
- [ ] Sem rolagem horizontal de 320 px até 1920 px; zoom de 200% e 400% (reflow) funcionam.
- [ ] Ordem visual igual à ordem do DOM (ordem de leitura e de tabulação).
- [ ] Imagens com proporção reservada.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *HTML5 e CSS3* (Casa do Código). Cap. 4.2 (box model) e 6 (display, float, clearfix, position, janela modal, grids).
- *Web Design Responsivo* (Casa do Código). Cap. 3 (tipos de medida e a fórmula do layout fluido).
- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 10.1 (princípio C.R.A.P.).
- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 4.2 e 4.3 (pequenas doses e hierarquia).

Skills relacionadas: `design-responsivo`, `arquitetura-css`, `design-system-tokens`.
