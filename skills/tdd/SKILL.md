---
name: tdd
description: Use ao implementar funcionalidade nova ou corrigir bug guiado por testes (vermelho, verde, refatorar), ao montar uma lista de testes ou ao avaliar a qualidade de uma suíte de testes. Baseado em Kent Beck (TDD) e Aniche (TDD no Mundo Real).
---

# TDD: Desenvolvimento Guiado por Testes

O objetivo do TDD, nas palavras que Beck atribui a Ron Jeffries, é "código limpo que funciona". Escreva código de produção apenas para fazer passar um teste que falhou, e elimine a duplicação logo em seguida. Esta skill resume o ciclo, as estratégias e os padrões dos livros; para os exemplos completos, leia os capítulos indicados.

## Quando usar

- Funcionalidade nova com regra de negócio (cálculos, validações, transições de estado).
- Correção de bug: primeiro um teste que reproduz o bug e falha.
- Antes de refatorar código sem cobertura (combine com a skill `refatoracao`).
- Revisão de uma suíte de testes lenta, frágil ou difícil de ler.

Quando não vale a pena (Aniche, cap. 11): protótipos descartáveis, exploração de uma API desconhecida (faça um *spike* e jogue fora), código puramente de infraestrutura que um teste de integração cobre melhor.

## O ciclo

1. **Lista de testes** (Beck, parte III, "Lista de testes"): antes de começar, anote os comportamentos que precisa provar. Comece pelo mais simples que ensina algo.
2. **Vermelho**: escreva um teste pequeno que falha. Rode e veja falhar pelo motivo certo.
3. **Verde**: faça passar do jeito mais rápido possível.
4. **Refatorar**: remova duplicação entre teste e código e dentro do código, com tudo verde.
5. Volte à lista, risque o item, acrescente os casos que surgiram.

## Estratégias para chegar ao verde (Beck, parte I e parte III)

- **Fazer de conta (Fake It)**: retorne uma constante; depois generalize. Útil quando não se sabe o caminho.
- **Triangular**: só generalize quando dois ou mais exemplos exigirem.
- **Implementação óbvia**: se a solução é clara, escreva direto. Se o teste falhar inesperadamente, volte a passos menores.
- **Passos de bebê** (Aniche, cap. 4): o tamanho do passo é ajustável. Diminua quando inseguro, aumente quando confiante.

## Qualidade do código de teste

- **Um comportamento por teste**, nome que descreve o comportamento: `deveRecusarSaqueAcimaDoSaldo`, não `testSaque2`.
- **Estrutura Arrange / Act / Assert** (preparar, agir, verificar), com o "agir" em uma linha.
- **Testes isolados** (Beck, parte III, "Teste isolado"): a ordem de execução não importa e nenhum teste depende de estado deixado por outro.
- **Builders e fábricas de dados de teste** (Aniche, cap. 6) para não repetir montagem de objetos.
- **Dublês com parcimônia** (Aniche, cap. 8): use mocks para colaboradores com efeito colateral (e-mail, fila, relógio, banco); não mocke objetos de valor nem a própria unidade testada.
- **Teste difícil de escrever é feedback de design** (Aniche, caps. 7 a 9): classes que fazem demais indicam baixa coesão; precisar acessar privados indica encapsulamento errado; mocks em cascata indicam violação da Lei de Deméter.
- **Pirâmide**: muitos testes de unidade rápidos, menos testes de integração (Aniche, cap. 10), poucos ponta a ponta.

## Particularidades para TypeScript (Node/Bun)

- Bun: `bun test` (API compatível com Jest: `describe`, `it`, `expect`). Node: `node --test` com `node:assert`, ou Vitest/Jest.
- Mantenha o modo watch ligado (`bun test --watch`, `vitest`) para o ciclo durar segundos.
- Injete dependências pelo construtor (interfaces TS) para trocar por dublês sem bibliotecas de mock.
- Relógio e aleatoriedade são dependências: injete um `Relogio` ou um `() => Date`.
- Repositórios Oracle: teste a regra de negócio com um repositório em memória que implementa a mesma interface; teste o repositório real em testes de integração contra um Oracle de teste (por exemplo, a imagem `gvenzl/oracle-free` em contêiner), com cada teste em transação revertida ao final.

## Exemplo do ritmo (ilustrativo)

```ts
// 1. Vermelho
it("deve somar valores na mesma moeda", () => {
  expect(Dinheiro.reais(5).somar(Dinheiro.reais(3))).toEqual(Dinheiro.reais(8));
});
// 2. Verde: implementação mínima em Dinheiro.somar
// 3. Refatorar: remover duplicação; próxima entrada da lista: "somar moedas diferentes lança erro"
```

## Saída esperada

Ao aplicar TDD numa tarefa, mostre ao usuário a lista de testes, e para cada item o teste escrito, a confirmação de que falhou, o código que o fez passar e a refatoração feita. Rode a suíte inteira antes de declarar a tarefa pronta.

## Fontes

Resumos e paráfrases; consulte os livros para os exemplos completos. As obras têm direitos autorais e não devem ser copiadas.

- Kent Beck, *TDD: Desenvolvimento Guiado por Testes* (Bookman). Prefácio (regras e mantra), parte I (exemplo do dinheiro), parte III (padrões: lista de testes, teste isolado, fazer de conta, triangular, implementação óbvia).
- Mauricio Aniche, *Test-Driven Development: Teste e Design no Mundo Real* (Casa do Código). Cap. 4 (passos de bebê), cap. 5 (testes que influenciam o design), cap. 6 (qualidade do teste e Test Data Builders), caps. 7 a 9 (coesão, acoplamento com mocks, encapsulamento), cap. 10 (integração), cap. 11 (quando não usar).
- *Testes Automatizados de Software: Um Guia Prático* (Casa do Código).
- Martin Fowler, *Refatoração*, cap. 4 ("Escrevendo testes").

Skills relacionadas: `refatoracao`, `revisao-de-codigo`, `arquitetura-ddd`, `praticas-xp`.
