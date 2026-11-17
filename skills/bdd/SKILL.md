---
name: bdd
description: Use ao descobrir e especificar comportamento com o negócio por meio de exemplos, escrever ou revisar cenários Dado/Quando/Então (Gherkin), conduzir uma conversa dos três amigos ou mapeamento de exemplos, ou ligar critérios de aceitação a testes automatizados. Baseado em BDD in Action (Smart) e More Agile Testing (Crispin e Gregory).
---

# BDD: desenvolvimento guiado por comportamento

BDD é, antes de tudo, uma conversa: negócio, desenvolvimento e teste descobrem juntos o comportamento certo usando exemplos concretos. Os cenários Gherkin são o registro dessa conversa e viram testes de aceitação. Sem a conversa, Gherkin é só um jeito verboso de escrever teste.

## Quando usar

- Uma história nova com regras de negócio ainda ambíguas.
- Escrever ou revisar critérios de aceitação e cenários `.feature`.
- Montar a suíte de testes de aceitação de um projeto.
- O negócio e o time discordam sobre "o que o sistema deveria fazer".

## Descoberta

1. **Comece pelo objetivo**: qual resultado de negócio a funcionalidade traz? (Feature injection / impact mapping: objetivo → atores → impactos → entregas.)
2. **Três amigos** (negócio, dev, teste) discutem a história antes do desenvolvimento.
3. **Mapeamento de exemplos**: para a história, liste as **regras**; para cada regra, **exemplos** concretos; anote as **perguntas** sem resposta. Muitas perguntas ou muitas regras indicam que a história deve ser dividida.
4. Os exemplos que ilustram as regras viram cenários.

## Escrevendo cenários

```gherkin
# language: pt
Funcionalidade: Frete grátis para clientes fidelidade
  Para aumentar a recompra
  Como loja
  Quero isentar o frete de clientes fidelidade acima de um valor mínimo

  Regra: Fidelidade com pedido a partir de R$ 200 tem frete grátis

    Cenário: Pedido acima do mínimo
      Dado um cliente fidelidade
      Quando ele fecha um pedido de R$ 250,00
      Então o frete cobrado é R$ 0,00

    Cenário: Pedido abaixo do mínimo
      Dado um cliente fidelidade
      Quando ele fecha um pedido de R$ 199,99
      Então o frete é calculado normalmente
```

Regras de escrita:

1. **Declarativo, não imperativo**: descreva o comportamento de negócio ("ele fecha um pedido"), não cliques e campos ("clica em Finalizar, preenche CEP").
2. **Um comportamento por cenário**, com um único `Quando`.
3. **Linguagem ubíqua** do domínio, a mesma do código.
4. **Dados relevantes visíveis, irrelevantes escondidos**: mostre o valor que importa para a regra (R$ 199,99), omita o resto.
5. Use **exemplos de borda** (exatamente no limite) e **casos negativos**.
6. `Esquema do Cenário` com `Exemplos` para variar só os dados; não para esconder vários comportamentos.
7. `Contexto` (Background) só para o que é comum e curto.
8. Nomes de cenário dizem o comportamento, não "Cenário 1".

## Automação

- **Cucumber.js** (`@cucumber/cucumber`) com TypeScript, ou **Playwright-BDD** quando o cenário precisa da interface.
- Passos (step definitions) finos: traduzem a frase e chamam a aplicação por uma camada de **tarefas/ações de domínio** (padrão Screenplay ou page objects de alto nível). Regra de negócio não fica no passo.
- Automatize pelo nível mais baixo que prova o comportamento: a maioria dos cenários deve rodar contra a API ou o caso de uso, não pelo navegador.
- Cenários rodam no CI; um cenário vermelho é uma regra de negócio quebrada.
- A suíte de cenários é **documentação viva**: publique o relatório para o negócio.

## Quadrantes de testes ágeis

BDD cobre testes voltados ao negócio que guiam o desenvolvimento. Complete com testes de unidade e componente (técnicos, guiam o código), testes exploratórios e de usabilidade (negócio, criticam o produto) e testes de desempenho e segurança (técnicos, criticam o produto). O time inteiro é responsável pela qualidade.

## Saída esperada

O mapa de exemplos (regras, exemplos, perguntas em aberto), os arquivos `.feature` em português, os step definitions em TypeScript chamando a camada de aplicação, e a lista de perguntas que precisam de resposta do negócio.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- John Ferguson Smart, *BDD in Action* (Manning). Descoberta pelo objetivo de negócio, especificação por exemplos, escrita de cenários, automação em camadas e documentação viva.
- Lisa Crispin e Janet Gregory, *More Agile Testing* (Addison-Wesley). Exemplos para guiar o desenvolvimento, quadrantes de testes ágeis e qualidade como responsabilidade do time.

Skills e agentes relacionados: `tdd`, `dsl`, agentes `teste-aceitacao-bdd` e `doc-historias-casos-uso`.
