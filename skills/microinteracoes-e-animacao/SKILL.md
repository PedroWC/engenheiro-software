---
name: microinteracoes-e-animacao
description: Use ao criar ou revisar feedback visual, transições, animações e microinterações (botão que confirma, toggle, carregamento, toast, arrastar, puxar para atualizar), escolher durações e curvas, ou garantir desempenho e prefers-reduced-motion. Baseado em HTML5 e CSS3, UX e Usabilidade (Caelum) e Introdução e boas práticas em UX Design.
---

# Microinterações e animação

Movimento na interface tem um trabalho: **explicar o que aconteceu**. Mostrar de onde veio um painel, confirmar que o clique foi recebido, indicar que algo está carregando. Animação que não explica nada é decoração, e decoração cobra tempo do usuário.

## Anatomia de uma microinteração

1. **Gatilho**: o que inicia (clique, gesto, mudança de dado, tempo).
2. **Regras**: o que acontece e em que ordem.
3. **Feedback**: o que a pessoa vê, ouve ou sente (vibração).
4. **Laços e modos**: o que muda na segunda vez, depois de um tempo, ou em outro modo (ex.: o "curtir" desfaz no segundo toque).

Descreva os quatro no handoff de qualquer microinteração; é o "contrato" do comportamento.

## Para que serve o movimento

| Função | Exemplo |
|---|---|
| Feedback imediato | Botão afunda ao pressionar; campo treme levemente no erro (sem exagero) |
| Estado do sistema | Skeleton, barra de progresso, spinner com texto |
| Continuidade espacial | Painel desliza do lado de onde veio; card expande para a tela de detalhe |
| Foco de atenção | Badge pulsa uma vez quando chega notificação |
| Personalidade | Pequena celebração ao concluir uma meta (raro e curto) |

## Tempos e curvas

- Feedback de toque/hover: **100–150 ms**. Transições de componente: **200–300 ms**. Entradas de tela grandes: **300–500 ms**. Acima de 500 ms parece lento.
- Entrada com `ease-out` (rápido no começo), saída com `ease-in`, mudança de posição com `ease-in-out`. Evite `linear` fora de spinners.
- Saída mais rápida que a entrada.
- Defina durações e curvas como tokens (`--duration-fast`, `--ease-standard`).
- Percepção de espera (limites clássicos de Nielsen): até ~0,1 s parece instantâneo; até ~1 s mantém o fluxo; depois de ~10 s a pessoa perde a atenção. Acima de 1 s, mostre progresso; acima de 10 s, permita fazer outra coisa.

## Implementação

- Anime só **`transform` e `opacity`** (rodam no compositor). Animar `width`, `height`, `top`, `left` ou `box-shadow` provoca layout e paint a cada quadro.
- `transition` para mudança de estado; `@keyframes` para sequências; **Web Animations API** quando o JS precisa controlar; **View Transitions API** para transição entre telas.
- `will-change` só durante a animação, nunca global.
- Transição em elemento que acabou de entrar no DOM precisa de um quadro de diferença (ou `@starting-style`).
- Com React, Framer Motion/Motion One resolvem entrada e saída de componentes.

```css
.c-toast { transition: transform var(--duration-base) var(--ease-out), opacity var(--duration-base) var(--ease-out); }
.c-toast[data-state='closed'] { transform: translateY(1rem); opacity: 0; }

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important; animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important; scroll-behavior: auto !important;
  }
}
```

Reduzir movimento não é zerar feedback: troque deslocamento por esmaecimento curto.

## Feedback e estados de espera

- **Otimismo**: em ações com alta chance de sucesso (curtir, marcar), atualize a interface na hora e desfaça com aviso se o servidor falhar.
- **Skeleton** quando o formato do conteúdo é conhecido; spinner só para ações curtas e localizadas (dentro do botão).
- **Toast** para confirmação que não exige ação, com `role="status"`, tempo suficiente para ler (≥ 5 s ou até fechar) e "Desfazer" quando possível; nunca para erro que exige ação.
- Arrastar e soltar sempre com alternativa por teclado e por botão.

## Antipadrões

- Animação de entrada em todo elemento da página ao rolar.
- Carrossel automático (move o conteúdo enquanto a pessoa lê; quase ninguém passa do primeiro slide).
- Spinner de tela cheia para operação de 200 ms (pisca e assusta).
- Parallax e autoplay sem respeitar `prefers-reduced-motion`.
- Algo que pisca mais de 3 vezes por segundo (risco de crise fotossensível).

## Checklist

- [ ] Cada animação tem uma função clara (feedback, estado, continuidade).
- [ ] Durações e curvas vêm dos tokens; nada acima de 500 ms em interação.
- [ ] Só `transform`/`opacity`; 60 fps no aparelho mais fraco da matriz.
- [ ] `prefers-reduced-motion` respeitado.
- [ ] Estados de espera acima de 1 s mostram progresso.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *HTML5 e CSS3* (Casa do Código). Cap. 8 (transformações, transições, 3D, keyframes e o cuidado com transições disparadas por JavaScript).
- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 9.4 (microinteractions) e 8.4 (padrões de interação comportamentais).
- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 4.5 (feedback do estado do sistema) e 5.3 (tempo do usuário).

Skills relacionadas: `design-system-tokens`, `pwa-e-performance-percebida`, `acessibilidade-web`.
