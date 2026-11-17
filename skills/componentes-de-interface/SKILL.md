---
name: componentes-de-interface
description: Use ao projetar, implementar ou revisar componentes de UI reutilizáveis (React/TSX, Vue, Web Components): API de props tipada em TypeScript, variantes, matriz de estados, composição, componentes headless, acessibilidade e testes. Baseado em Progressive web apps com React, CSS Eficiente e Introdução e boas práticas em UX Design.
---

# Componentes de interface

Um componente é uma classe com contrato público: as props são a interface, o markup e o estilo são a implementação. As regras de clean code valem inteiras: responsabilidade única, nomes que revelam intenção, poucas dependências e nada de surpresas.

## Antes de criar

1. Já existe no design system? Reuse ou estenda.
2. Já existe um primitivo acessível (Radix, React Aria, Headless UI, Ark)? Para combobox, menu, diálogo, abas e datepicker, **não escreva do zero**: o comportamento de teclado e ARIA é difícil de acertar.
3. Ele aparece em pelo menos dois lugares? Senão, deixe-o local até se repetir.

## Separação de responsabilidades

| Camada | Responsabilidade | Exemplo |
|---|---|---|
| **Primitivo/headless** | Comportamento, teclado, ARIA, estado | `useDisclosure`, `<Dialog.Root>` |
| **Componente de UI** | Aparência por tokens, variantes, slots | `<Button variant="primary">` |
| **Componente de domínio** | Linguagem do negócio, composição de UI | `<PedidoResumo pedido={p} />` |
| **Contêiner/página** | Dados, efeitos, rotas | `PedidoPage` com query |

Componente de UI **não** busca dados nem conhece regra de negócio. Componente de domínio não define cor. Regra de negócio fica em funções puras ou serviços testáveis, e as chamadas HTTP num cliente de API tipado que valida a resposta na borda (Zod/Valibot).

## API tipada

```tsx
type ButtonVariant = 'primary' | 'secondary' | 'ghost' | 'danger';
type ButtonSize = 'sm' | 'md' | 'lg';

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: ButtonVariant;
  size?: ButtonSize;
  loading?: boolean;
  iconStart?: React.ReactNode;
}

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(function Button(
  { variant = 'primary', size = 'md', loading = false, iconStart, children, disabled, className, ...rest },
  ref,
) {
  return (
    <button
      ref={ref}
      type={rest.type ?? 'button'}
      className={cx('c-button', `c-button--${variant}`, `c-button--${size}`, className)}
      disabled={disabled || loading}
      aria-busy={loading || undefined}
      {...rest}
    >
      {loading ? <Spinner aria-hidden="true" /> : iconStart}
      <span className="c-button__label">{children}</span>
    </button>
  );
});
```

Regras de API:

- **Variantes por união de literais**, não por booleanos que se excluem (`primary` e `danger` juntos não existe). Para muitas variantes, use `cva`/`tailwind-variants` ou um mapa tipado.
- Estenda os atributos nativos e repasse `...rest` e `ref`: o componente continua sendo um `button`.
- `type="button"` por padrão (evita submeter formulário sem querer).
- **Composição em vez de configuração**: `children` e slots (`<Card.Header>`) em vez de 15 props `title`, `subtitle`, `headerIcon`.
- Componentes compostos (*compound components*) compartilham estado por contexto: `<Tabs><Tabs.List/><Tabs.Panel/></Tabs>`.
- Controlado **e** não controlado: `value`/`onChange` e `defaultValue`.
- Nomes de eventos no padrão `onAlgumaCoisa`; nada de passar `setState` para filho.

## Matriz de estados

Projete e teste **todos** antes de dizer que o componente está pronto:

| Estado visual | Estado de dados |
|---|---|
| padrão, hover, foco visível, ativo/pressionado, desabilitado, selecionado | carregando (skeleton), vazio (com próxima ação), erro (com recuperação), parcial, sucesso, offline |

Inclua também: texto muito longo, texto em outro idioma, zero itens, mil itens, imagem que não carregou, tema escuro, zoom 200%.

## Estilo

- Tokens semânticos ou de componente; nenhum valor literal.
- Classes BEM ou CSS Modules; estado por atributo (`[aria-pressed='true']`, `[data-state='open']`).
- O componente não define margem externa: quem posiciona é o layout pai (objetos de pilha e grade).

## Desempenho

- Listas longas: virtualização (TanStack Virtual) a partir de algumas centenas de itens.
- `memo` e `useCallback` só depois de medir com o Profiler.
- Carregamento sob demanda (`lazy` + `Suspense`) para componentes pesados (editor, gráfico, mapa).

## Testes

- Testing Library com consultas por papel e rótulo (`getByRole('button', { name: 'Salvar' })`): se não acha pelo papel, o componente está inacessível.
- Teste de interação com `user-event` (teclado incluso).
- História do Storybook por estado + teste visual + axe.

## Checklist

- [ ] Responsabilidade única; UI separada de dados e domínio.
- [ ] Props tipadas sem `any`; variantes como união; `ref` e atributos nativos repassados.
- [ ] Todos os estados da matriz desenhados e testados.
- [ ] Teclado e leitor de tela funcionam (APG quando composto).
- [ ] Só tokens; sem margem externa própria.
- [ ] Documentado com quando usar e quando **não** usar.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Progressive web apps - Construa aplicações progressivas com React* (Casa do Código). Cap. 2 (engrenagens do React), 4–6 (definir componentes, estado, fluxo de eventos, componentes complexos e domínio).
- *CSS Eficiente* (Casa do Código). Cap. 3 (objetos), 4.5–4.6 (módulo e estado) e 5 (BEM).
- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 7 (biblioteca de padrões).

Skills relacionadas: `design-system-tokens`, `acessibilidade-web`, `formularios-e-microtextos`, `typescript-node`, `design-patterns`.
