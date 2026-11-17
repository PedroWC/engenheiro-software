---
name: dsl
description: Use quando regras de negócio mudam com frequência e precisam ser lidas ou escritas pelo negócio, ao criar uma API fluente ou linguagem interna em TypeScript, ou ao avaliar uma DSL externa (parser, gramática, interpretador) para regras, filtros ou configurações. Baseado em DSL: Quebre a barreira entre desenvolvimento e negócios (Casa do Código) e DDD (Evans).
---

# Linguagens específicas de domínio (DSL)

Uma DSL é uma linguagem pequena, feita para expressar um único tipo de problema na linguagem do negócio: regras de preço, elegibilidade, roteamento, filtros. Bem feita, aproxima o código da linguagem ubíqua do DDD. Mal feita, vira uma linguagem de programação ruim que só um desenvolvedor entende.

## Quando usar

- As mesmas regras são reescritas a cada mudança comercial, e o negócio precisa lê-las ou validá-las.
- Há muitas combinações de condições que viram `if` aninhados.
- Configurações complexas que hoje são JSON difícil de ler.
- Construir objetos ou consultas com uma API fluente legível.

**Não crie uma DSL** se as regras mudam pouco, se só desenvolvedores vão ler, ou se uma tabela de decisão no banco resolve. Comece pela opção mais simples.

## Escada de opções (da mais simples para a mais cara)

1. **Código bem nomeado** com objetos de domínio e Specification (`clienteVip.e(compraAcimaDe(500))`).
2. **Dados**: tabela de regras no Oracle ou arquivo de configuração validado por schema, interpretado por código.
3. **DSL interna**: API fluente ou builder em TypeScript. Ganha tipagem, autocompletar e ferramentas de graça.
4. **DSL externa**: sintaxe própria (texto do negócio), com parser e interpretador. Só quando o negócio vai escrever as regras sem um desenvolvedor.

## DSL interna em TypeScript

- Modele primeiro o **modelo semântico**: os objetos que representam a regra (`Regra`, `Condicao`, `Acao`). A DSL é só uma forma agradável de construir esse modelo.
- Encadeamento de métodos que retornam objetos imutáveis; tipos que só permitem a próxima palavra válida (*builder* em etapas).
- Nomes da linguagem ubíqua, sem jargão técnico.
- O modelo deve poder ser testado e exibido (gerar um texto legível da regra para o negócio conferir).

```ts
const descontoBlackFriday = regra("Black Friday")
  .quando(categoria("eletronicos").e(valorMinimo(reais(1000))))
  .entao(descontoPercentual(10))
  .vigente(entre("2026-11-27", "2026-11-30"));

motor.aplicar([descontoBlackFriday], pedido);
```

## DSL externa

- Defina a **gramática** por escrito (EBNF) antes do parser, com exemplos reais escritos com o negócio.
- Use um gerador de parser ou combinadores (Chevrotain, Ohm, Peggy) em vez de regex; regex não lida com aninhamento.
- Pipeline: texto → tokens → árvore sintática → validação semântica → modelo semântico → execução. Cada etapa testada separadamente.
- **Mensagens de erro** com linha, coluna e sugestão, em português do negócio; é a parte que mais decide a adoção.
- **Segurança**: o interpretador só executa o que a linguagem permite. Nunca use `eval` ou `new Function` com texto do usuário. Limite tempo e recursos.
- Versione as regras (quem mudou, quando, por quê) e permita testar uma regra antes de publicá-la.

## Regras

- A DSL expressa **o quê**, não **como**: sem laços nem variáveis, se der.
- Toda regra escrita na DSL tem testes de exemplo (combine com a skill `bdd`: os cenários Dado/Quando/Então já são uma DSL de especificação).
- O modelo semântico fica no domínio; parser e editor ficam na borda.

## Saída esperada

A justificativa para criar a DSL (e a alternativa mais simples descartada), exemplos de regras escritas nela, o modelo semântico em TypeScript, a gramática (se externa) e os testes.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *DSL: Quebre a barreira entre desenvolvimento e negócios* (Casa do Código). DSLs internas e externas, modelo semântico, APIs fluentes e o uso de DSLs para aproximar código e negócio.
- Eric Evans, *Domain-Driven Design Referência*. Linguagem ubíqua, Specification e design flexível.
- Gamma e outros, *Padrões de Projetos*. Interpreter, Composite e Builder.

Skills relacionadas: `arquitetura-ddd`, `design-patterns`, `bdd`.
