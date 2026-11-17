---
name: design-patterns
description: Use ao escolher, aplicar ou revisar um padrão de projeto GoF (criacional, estrutural ou comportamental) em código orientado a objetos, ou quando o código mostra um problema recorrente de criação, composição ou variação de comportamento. Baseado em Padrões de Projeto (GoF) e Princípios de Design e Padrões de Projeto (Robert C. Martin).
---

# Padrões de Projeto (GoF)

Um padrão é uma solução nomeada para um problema de design que se repete. Ele vale pelo problema que resolve, não pela estrutura de classes. Esta skill ajuda a partir do problema concreto até o padrão certo, aplicado em TypeScript, e a recusar o padrão quando ele só adiciona camadas.

## Quando usar

- Há um `switch`/`if` por tipo que cresce a cada nova variação.
- A criação de objetos está espalhada, ou depende de configuração e ambiente.
- Uma classe precisa de comportamentos combináveis que a herança não resolve sem explodir em subclasses.
- É preciso integrar uma API externa ou legada sem contaminar o domínio.
- Na revisão de código, para nomear o padrão que já existe e checar se foi bem aplicado.

## Regras

1. **Problema primeiro.** Escreva em uma frase o que muda e o que deve ficar estável. Se não houver variação real hoje, não aplique o padrão (YAGNI); deixe o código simples e fácil de refatorar para ele depois.
2. **Programe para uma interface, não para uma implementação** e **prefira composição a herança**: os dois princípios que o GoF coloca na introdução do livro guiam quase todos os padrões.
3. **Encapsule o que varia**: o padrão isola o ponto de variação atrás de uma abstração estável (Aberto/Fechado e Inversão de Dependência, em Martin).
4. **Use o nome do padrão no código** quando ajudar o leitor (`PrecoStrategy`, `PedidoBuilder`), mas não como sufixo obrigatório.
5. **Um padrão por problema.** Combinar Factory + Strategy + Decorator num caso simples é sinal de excesso.

## Do problema ao padrão

| Problema | Padrão | Alternativa mais simples em TS |
|---|---|---|
| Algoritmo que varia por regra/cliente | **Strategy** | Mapa `Record<Tipo, (x) => y>` de funções |
| Criar família de objetos coerentes (ex.: driver Oracle x memória) | **Abstract Factory** | Função fábrica + injeção no composition root |
| Construção com muitos parâmetros opcionais e validação | **Builder** | Objeto de opções tipado + fábrica estática |
| Escolher a subclasse a instanciar | **Factory Method** | Fábrica estática `Pedido.criar(...)` |
| Adicionar responsabilidades (log, cache, retry) sem mexer na classe | **Decorator** | Função de alta ordem que embrulha a original |
| Interface externa incompatível com a sua porta | **Adapter** | — (é o adaptador de portas e adaptadores) |
| Simplificar um subsistema complexo | **Facade** | Módulo com poucas funções exportadas |
| Reagir a eventos sem acoplar emissor e receptor | **Observer** | `EventEmitter` do Node ou eventos de domínio |
| Comportamento que muda com o estado (pedido aberto, pago, cancelado) | **State** | União discriminada + `switch` exaustivo, se os estados forem poucos |
| Encapsular uma ação para enfileirar, desfazer ou auditar | **Command** | Objeto `{ tipo, payload }` + handler |
| Esqueleto fixo com passos variáveis | **Template Method** | Strategy injetada (composição) |
| Árvore parte-todo tratada de forma uniforme | **Composite** | — |
| Controle de acesso, lazy load ou chamada remota | **Proxy** | `Proxy` nativo do JS, com moderação |
| Uma única instância compartilhada | **Singleton** | Evite: use um módulo ou registre uma instância única no contêiner de DI |

## Aplicação em TypeScript

- Modele a abstração como `interface` e injete pelo construtor; nada de `new` da implementação concreta dentro da regra de negócio.
- Monte as dependências num **composition root** (o `main.ts` ou o bootstrap do servidor).
- Prefira `readonly` e objetos imutáveis nos participantes.
- Em Strategy e State, um `switch` exaustivo com `never` no `default` dá segurança de tipos quando as variações são fechadas; use classes quando cada variação tem estado ou dependências próprias.

```ts
interface RegraDeFrete { calcular(pedido: Pedido): Dinheiro }

class FreteFixo implements RegraDeFrete { /* ... */ }
class FretePorPeso implements RegraDeFrete { /* ... */ }

class CalculadoraDePedido {
  constructor(private readonly frete: RegraDeFrete) {}
  total(p: Pedido): Dinheiro { return p.subtotal().somar(this.frete.calcular(p)) }
}
```

## Sinais de abuso

- Interface com uma única implementação e nenhuma perspectiva de segunda (exceto portas para infraestrutura, que existem para testes).
- Singleton usado como variável global, escondendo dependências e quebrando testes.
- Hierarquias profundas de Template Method; troque por composição.
- Factory que só faz `new` sem decidir nada.

## Saída esperada

Ao recomendar um padrão, diga: o problema em uma frase, o padrão escolhido e por quê, a alternativa mais simples considerada, o diagrama mínimo dos participantes (interface, implementações, cliente) e o código em TypeScript. Na revisão, aponte o padrão mal aplicado e a forma mais simples de corrigi-lo.

## Fontes

Resumos com palavras próprias; consulte os livros para a estrutura completa de cada padrão. As obras têm direitos autorais e não devem ser copiadas.

- Gamma, Helm, Johnson e Vlissides, *Padrões de Projetos* (Bookman). Introdução (como os padrões resolvem problemas de design, composição x herança), estudo de caso do editor Lexi, e o catálogo de padrões criacionais, estruturais e comportamentais.
- Robert C. Martin, *Princípios de Design e Padrões de Projeto*. SOLID como base para entender por que os padrões funcionam.
- Robert C. Martin, *Arquitetura Limpa*. Princípios SOLID e o papel das abstrações nas fronteiras.

Skills relacionadas: `arquitetura-ddd`, `refatoracao`, `typescript-node`, `dsl`.
