---
name: design-system-tokens
description: Use ao criar, organizar ou revisar um design system, uma biblioteca de padrões ou design tokens (cores, tipografia, espaçamento, raio, sombra, movimento), temas claro/escuro e white label, ou ao padronizar uma interface inconsistente. Baseado em Introdução e boas práticas em UX Design, UX e Usabilidade (Caelum) e CSS Eficiente.
---

# Design system e design tokens

Design system é o **contrato** entre design e código: decisões visuais com nome, versionadas e reaproveitadas. Tokens são a camada mais baixa desse contrato; componentes e padrões de interação ficam por cima. Uma biblioteca de padrões não mata a criatividade: ela libera tempo para os problemas que ainda não foram resolvidos.

## Quando usar

- Interface com 14 tons de cinza, 9 tamanhos de fonte e espaçamentos aleatórios.
- Produto com mais de um time de front, mais de uma marca ou tema escuro.
- Começo de projeto: definir a base antes do primeiro componente.

## As três camadas de tokens

| Camada | Exemplo | Quem usa |
|---|---|---|
| **Primitivo** (valor bruto) | `--blue-600: oklch(52% 0.18 255)`; `--space-4: 1rem` | Só os tokens semânticos. Nunca um componente. |
| **Semântico** (intenção) | `--color-action-primary: var(--blue-600)`; `--color-text-muted`; `--space-inset-md` | Componentes e layouts. |
| **Componente** (opcional) | `--button-bg: var(--color-action-primary)` | Só aquele componente; facilita variações e white label. |

Trocar o tema é trocar **o mapeamento** do semântico para o primitivo; nenhum componente muda. É o princípio de inversão de dependência: o componente depende da abstração (`--color-surface`), não do detalhe (`#fff`).

## Categorias mínimas

- **Cor**: superfície, texto, borda, ação, feedback (sucesso, alerta, erro, informação), foco. Cada par texto/fundo validado por contraste (skill `tipografia-e-cor`).
- **Tipografia**: famílias, escala de tamanhos, pesos, alturas de linha, espaçamento de letras.
- **Espaçamento**: escala única (base 4 ou 8 px: 4, 8, 12, 16, 24, 32, 48, 64).
- **Forma**: raios, larguras de borda.
- **Elevação**: sombras e `z-index` nomeados (`--z-modal`, `--z-toast`), nunca `9999`.
- **Movimento**: durações e curvas (`--duration-fast: 120ms`, `--ease-out`), respeitando `prefers-reduced-motion`.
- **Breakpoints**: por conteúdo, documentados como tokens mesmo que o CSS não aceite variável em media query.

## Nomenclatura

`categoria-propriedade-variante-estado`: `color-text-primary`, `color-action-primary-hover`, `space-stack-lg`. Nomeie pela **intenção**, não pela aparência (`color-danger`, não `color-red`). Mantenha o vocabulário igual no Figma, no código e na documentação.

## Fonte única e distribuição

Guarde os tokens em JSON no formato do W3C Design Tokens Community Group e gere CSS, TypeScript e, se preciso, Android/iOS com **Style Dictionary**. Em TypeScript, exporte tipos para impedir valor fora da escala:

```ts
// tokens/space.ts (gerado)
export const space = { 1: '0.25rem', 2: '0.5rem', 3: '0.75rem', 4: '1rem', 6: '1.5rem', 8: '2rem' } as const;
export type SpaceToken = keyof typeof space;

// componente aceita só a escala
interface StackProps { gap?: SpaceToken; children: React.ReactNode }
```

```css
/* settings/tokens.css */
:root {
  --color-surface: var(--gray-0);
  --color-text: var(--gray-900);
  --color-action-primary: var(--blue-600);
}
:root[data-theme='dark'] {
  --color-surface: var(--gray-950);
  --color-text: var(--gray-50);
  --color-action-primary: var(--blue-400);
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme='light']) { /* mesmo mapeamento do tema escuro */ }
}
```

## Biblioteca de componentes e documentação

1. **Inventário** antes de criar: capture as telas, agrupe botões, campos, cards e cores iguais; o tamanho da bagunça vira argumento para investir.
2. Para cada componente documente: propósito, quando **não** usar, anatomia, variantes, estados, acessibilidade (teclado, papel ARIA), conteúdo (tamanho de rótulo, tom) e exemplo de código.
3. Use **Storybook** (ou similar) como vitrine viva, com testes visuais (Chromatic, Playwright screenshots) e axe por história.
4. **Versione** com SemVer e changelog: renomear um token é breaking change. Ofereça codemod ou alias de transição.
5. Governança: quem aprova um componente novo? Regra prática: algo vira padrão depois de aparecer em **três** lugares.

## Checklist

- [ ] Nenhum valor literal de cor, espaço ou sombra em componente.
- [ ] Componentes usam só tokens semânticos ou de componente.
- [ ] Tema escuro e alto contraste testados, não apenas "invertidos".
- [ ] Todos os pares de cor semânticos passam no contraste AA.
- [ ] Tokens têm fonte única e são gerados para cada plataforma.
- [ ] Changelog e política de depreciação publicados.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 7 (biblioteca de padrões: vantagens, entregável final, padronização × criatividade).
- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 8 (padrões de design de interação) e 10 (especificação do design, princípio C.R.A.P.).
- *CSS Eficiente* (Casa do Código). Cap. 4.7 (camada de tema no SMACSS) e 6.3 (variáveis).

Skills relacionadas: `arquitetura-css`, `tipografia-e-cor`, `componentes-de-interface`, `microinteracoes-e-animacao`.
