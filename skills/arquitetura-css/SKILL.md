---
name: arquitetura-css
description: Use ao organizar, escrever ou revisar CSS de um projeto (especificidade, nomenclatura, OOCSS, SMACSS, BEM, ITCSS, cascade layers, CSS Modules, Sass, Tailwind) ou quando o CSS virou uma guerra de !important. Baseado em CSS Eficiente e HTML5 e CSS3 (Casa do Código).
---

# Arquitetura de CSS

CSS é código: tem acoplamento, coesão e dívida técnica. O objetivo é que qualquer pessoa consiga **adicionar** um estilo sem medo de **quebrar** outro. As mesmas ideias de clean code valem aqui: nomes que revelam intenção, responsabilidade única por classe e dependências explícitas.

## Quando usar

- Projeto novo: escolher a convenção e a estrutura de pastas antes do primeiro componente.
- CSS legado com seletores longos, IDs, `!important` e efeitos colaterais.
- Revisão de PR que mexe em estilos globais.

## Especificidade: o acoplamento do CSS

A ordem de peso é: estilo inline → ID → classe, pseudoclasse e atributo → elemento e pseudoelemento. O navegador lê o seletor **da direita para a esquerda**, então `.menu ul li a` primeiro encontra todos os `a` da página.

Regras:

1. **Não use ID como seletor de estilo.** ID serve para âncora, `label for` e JavaScript. Um ID vence 255 classes no gosto do cascata e impede reuso.
2. **Mantenha a especificidade baixa e plana**: uma classe por seletor sempre que possível (`.card__title`, não `.sidebar .card h2`).
3. **`!important` só em utilitários de estado** que precisam vencer sempre (ex.: `.u-hidden`). Em qualquer outro lugar é sinal de arquitetura quebrada.
4. **Não estilize por posição no DOM** (`div > div:nth-child(3)`): o HTML muda e o estilo some.

## Os quatro modelos e quando escolher cada um

| Modelo | Ideia central | Use quando |
|---|---|---|
| **OOCSS** | Separe **estrutura de pele** (caixa × cores) e **contêiner de conteúdo** (o objeto não depende de onde está). | Sempre, como princípio: é o SRP aplicado ao CSS. |
| **SMACSS** | Categorize regras em **Base, Layout, Módulo, Estado e Tema**, com prefixos (`l-`, `is-`, `theme-`). | Sites com muitas páginas e equipe que precisa de um mapa mental. |
| **BEM** | **Bloco__Elemento--Modificador**: o nome diz a quem a regra pertence. | Componentes reutilizáveis; combina bem com qualquer framework. |
| **ITCSS** | Triângulo invertido: **Settings → Tools → Generic → Elements → Objects → Components → Utilities**, da regra mais genérica e de menor especificidade para a mais específica. | Para ordenar os arquivos e o `@import`/`@layer`. |

Na prática, a combinação recomendada é **ITCSS para a ordem, BEM para os nomes e OOCSS como princípio**, com o SMACSS emprestando os prefixos de estado (`is-open`, `has-error`).

## CSS moderno que resolve o mesmo problema

- **`@layer`** (cascade layers) implementa o ITCSS no próprio navegador: `@layer settings, generic, elements, objects, components, utilities;`. Camada posterior vence anterior, independentemente da especificidade.
- **Custom properties** substituem a maior parte das variáveis de Sass e permitem tema em tempo de execução (ver skill `design-system-tokens`).
- **`:where()`** zera a especificidade de seletores de base; **`:is()`** encurta listas.
- **Aninhamento nativo** existe, mas a regra de ouro do Sass vale: no máximo 2 a 3 níveis, senão você recria o problema da especificidade.
- **CSS Modules / CSS-in-JS / Tailwind**: escopam nomes automaticamente. Ainda assim mantenha tokens e camadas; utilitários sem tokens viram valores mágicos espalhados.

## Pré-processadores

Use Sass só pelo que o CSS nativo não faz bem: mixins para padrões repetidos, funções de cálculo, laços para gerar escalas. Prefira **mixin ou classe compartilhada** a `@extend`, que gera seletores imprevisíveis. Automatize com o bundler (Vite, esbuild) em vez de task runners manuais; a ideia do livro (build reproduzível: compilar, prefixar com Autoprefixer, minificar, otimizar imagens) continua válida.

## Estrutura sugerida

```
src/styles/
  settings/   tokens.css            (custom properties; nenhuma regra gerada)
  tools/      mixins.scss           (só se usar Sass)
  generic/    reset.css, box-sizing.css
  elements/   typography.css        (h1..h6, a, p sem classe)
  objects/    o-stack.css, o-cluster.css, o-grid.css   (layout sem pele)
  components/ c-button.css, c-card.css                  (ou junto do componente)
  utilities/  u-visually-hidden.css, u-hidden.css
  main.css    (@layer + @import na ordem acima)
```

## Checklist de revisão

- [ ] Nenhum seletor por ID; nenhum `!important` fora de utilitários.
- [ ] Nomes revelam o componente dono (BEM ou módulo escopado).
- [ ] Nenhum valor mágico: cores, espaços, raios e sombras vêm de tokens.
- [ ] Estados por classe ou atributo (`is-open`, `[aria-expanded="true"]`), não por estilo inline do JS.
- [ ] Estilo de impressão (`@media print`) para telas que viram relatório.
- [ ] Sem CSS morto: rode a cobertura do DevTools ou uma ferramenta de purge antes de "limpar no olho".

## Antipadrões

- Classe com nome de aparência (`.vermelho-grande`): muda o design, o nome mente.
- Um `styles.css` de 5 mil linhas sem ordem.
- Sobrescrever framework com seletores cada vez mais longos em vez de configurá-lo pelos tokens.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *CSS Eficiente* (Casa do Código). Cap. 2 (especificidade e leitura dos seletores), 3 (OOCSS), 4 (SMACSS), 5 (BEM), 6 (pré-processadores), 7 (namespaces), 8 (task runners) e 9 (ITCSS).
- *HTML5 e CSS3* (Casa do Código). Cap. 4 (reset, box model, pseudoelementos, arquitetar CSS para o futuro, estilos de impressão).

Skills relacionadas: `design-system-tokens`, `layout-e-grid`, `componentes-de-interface`, `refatoracao`.
