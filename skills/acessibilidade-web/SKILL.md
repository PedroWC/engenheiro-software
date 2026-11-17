---
name: acessibilidade-web
description: Use ao construir ou auditar acessibilidade de páginas e componentes web (WCAG 2.2 AA, HTML semântico, ARIA, teclado e foco, leitores de tela, formulários acessíveis, mídia, movimento) ou ao configurar testes automáticos com axe. Baseado em HTML5 e CSS3, A Web Mobile e UX e Usabilidade (Caelum), com a WCAG como norma.
---

# Acessibilidade web

Acessibilidade não é um recurso extra: é a interface funcionando para pessoas que usam teclado, leitor de tela, ampliação, comando de voz, conexão lenta ou uma mão ocupada. No Brasil, a Lei Brasileira de Inclusão (Lei 13.146/2015) e o eMAG tornam isso obrigação para muitos sistemas. A meta padrão é **WCAG 2.2 nível AA**.

## Os quatro princípios (POUR)

| Princípio | Pergunta | Exemplos de critério |
|---|---|---|
| **Perceptível** | A pessoa consegue perceber o conteúdo? | 1.1.1 texto alternativo, 1.3.1 informação e relações, 1.4.3 contraste, 1.4.10 reflow, 1.4.11 contraste não textual |
| **Operável** | Consegue operar? | 2.1.1 teclado, 2.4.3 ordem do foco, 2.4.7 foco visível, 2.4.11 foco não encoberto, 2.5.8 tamanho do alvo (24×24) |
| **Compreensível** | Entende e prevê o comportamento? | 3.1.1 idioma da página, 3.2.2 sem mudança inesperada, 3.3.1 identificação de erro, 3.3.2 rótulos, 3.3.8 autenticação acessível |
| **Robusto** | Funciona com tecnologias assistivas? | 4.1.2 nome, papel e valor; 4.1.3 mensagens de status |

## Regra 1: HTML semântico antes de ARIA

- `button` para ação, `a href` para navegação. `div onClick` não recebe foco, não responde a Enter/Espaço e não tem papel.
- Marcos: `header`, `nav`, `main` (um por página), `aside`, `footer`. Títulos `h1`→`h6` sem pular nível; um `h1` por página.
- Listas são `ul/ol`, tabelas de dados são `table` com `th scope` e `caption`.
- `<html lang="pt-BR">`; `title` único por página/rota (em SPA, atualize o título e anuncie a troca de rota).
- **Primeira regra do ARIA**: se existe elemento nativo, use-o. ARIA errado é pior que nenhum ARIA.

## Teclado e foco

- Tudo que funciona com mouse funciona com teclado, na ordem visual. `tabindex` só `0` ou `-1`; nunca positivo.
- **Foco visível** sempre: `:focus-visible { outline: 3px solid var(--color-focus); outline-offset: 2px; }`. Nunca `outline: none` sem substituto.
- Link "Pular para o conteúdo" como primeiro elemento focável.
- **Modal**: use `<dialog>` com `showModal()` (prende o foco e trata Esc nativamente); ao fechar, devolva o foco ao botão que abriu. Fundo fica `inert`.
- Componentes compostos (abas, menu, listbox, combobox) seguem os padrões do **ARIA Authoring Practices Guide (APG)**: setas movem dentro do grupo, Tab sai do grupo (roving tabindex).
- Foco não pode ficar escondido atrás de cabeçalho fixo (`scroll-padding-top`).

## Nome, papel, estado

- Todo controle tem **nome acessível**: texto visível, `label`, `aria-label` (ícone sozinho) ou `aria-labelledby`.
- Estados refletidos em atributos: `aria-expanded`, `aria-pressed`, `aria-selected`, `aria-current="page"`, `aria-invalid`, `disabled`.
- Mensagens dinâmicas: `role="status"` (educado) para "Salvo", `role="alert"` para erro crítico. A região precisa existir no DOM **antes** da mensagem entrar.
- Imagem informativa: `alt` descreve a função ("Gráfico de vendas: alta de 12% em março"). Decorativa: `alt=""`. Imagem com texto: o texto vai no `alt`.

## Formulários

- `label for` ligado a cada campo; placeholder não é rótulo.
- Agrupe rádios e checkboxes com `fieldset` + `legend`.
- Erro: texto perto do campo, ligado por `aria-describedby`, `aria-invalid="true"`, foco ou resumo no topo com links para os campos.
- `autocomplete` correto (`email`, `given-name`, `postal-code`, `one-time-code`) ajuda deficiência motora e cognitiva.
- Não exija decorar nem transcrever (critério 3.3.8): permita colar senha e use gerenciador de senha.
- Tempo limite: avise e permita estender.

## Visual, movimento e mídia

- Contraste 4.5:1 (texto) e 3:1 (componentes, foco); nada só por cor (skill `tipografia-e-cor`).
- Não bloqueie zoom (`user-scalable=no` e `maximum-scale=1` são proibidos). Layout deve refluir em 320 px de largura CSS.
- `prefers-reduced-motion: reduce` desliga parallax, autoplay e animações grandes. Nada pisca mais de 3 vezes por segundo.
- Vídeo com legenda; áudio com transcrição; autoplay sem som e com pausa.
- Alvo de toque: mínimo 24×24 px (AA); recomendado 44×44 px.

## Testes

1. **Automático** (pega cerca de 30 a 40% dos problemas): `@axe-core/playwright` nos testes E2E, `eslint-plugin-jsx-a11y` no lint, Lighthouse no CI.
   ```ts
   import AxeBuilder from '@axe-core/playwright';
   test('checkout sem violações WCAG AA', async ({ page }) => {
     await page.goto('/checkout');
     const result = await new AxeBuilder({ page }).withTags(['wcag2a', 'wcag2aa', 'wcag22aa']).analyze();
     expect(result.violations).toEqual([]);
   });
   ```
2. **Teclado**: percorra a tela só com Tab, Shift+Tab, Enter, Espaço, Esc e setas.
3. **Leitor de tela**: NVDA + Firefox/Chrome (Windows), VoiceOver + Safari (macOS/iOS), TalkBack (Android). Navegue por títulos e marcos.
4. **Zoom 200%/400%** e modo de alto contraste.
5. Melhor ainda: teste com pessoas com deficiência.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas. A referência normativa é a WCAG 2.2 (W3C) e o APG.

- *HTML5 e CSS3* (Casa do Código). Cap. 3 (tags semânticas do HTML5) e 7 (formulários, mensagens de ajuda e de erro).
- *A Web Mobile* (Casa do Código). Cap. 12 (não remover o zoom), 16 (media queries e acessibilidade), 24–26 (input types e formulários).
- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 8.1 (heurísticas) e 9 (alvos de toque, Lei de Fitts).

Skills relacionadas: `formularios-e-microtextos`, `componentes-de-interface`, `tipografia-e-cor`, `heuristicas-de-usabilidade`.
