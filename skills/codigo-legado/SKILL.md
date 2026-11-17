---
name: codigo-legado
description: Use ao alterar código sem testes ou difícil de testar (código legado), quando é preciso colocar uma classe ou função sob teste, encontrar pontos de costura, escrever testes de caracterização ou quebrar dependências antes de mudar o comportamento. Baseado em Trabalho Eficaz com Código Legado (Feathers) e Refatoração (Fowler).
---

# Código Legado

Para Feathers, código legado é simplesmente código sem testes. Sem testes, toda mudança é "editar e rezar". O objetivo desta skill é trocar isso por "cobrir e modificar": colocar uma rede de segurança mínima em volta do trecho que vai mudar, e só então mudar.

## Quando usar

- Corrigir bug ou adicionar funcionalidade num trecho sem cobertura.
- Uma classe não pode ser instanciada num teste (construtor acessa banco, rede, singleton, relógio).
- Um método enorme precisa mudar e ninguém sabe exatamente o que ele faz.
- Antes de uma refatoração maior em sistema antigo (combine com `refatoracao`).

## O algoritmo de mudança

1. **Identifique os pontos de mudança**: onde exatamente o código vai mudar.
2. **Encontre os pontos de teste**: onde dá para observar o efeito da mudança (retorno, estado, chamada a um colaborador).
3. **Quebre as dependências** que impedem colocar esse trecho num teste, com a menor alteração possível e sem testes ainda, por isso com muito cuidado (refatorações automáticas da IDE, passos mecânicos).
4. **Escreva testes de caracterização**: testes que registram o comportamento atual, certo ou errado.
5. **Faça a mudança** com TDD e **refatore** com os testes verdes.

## Testes de caracterização

- Chame o código com uma entrada, coloque uma asserção que você sabe que vai falhar, e use a mensagem de falha para descobrir o valor real. Fixe esse valor no teste.
- Eles documentam o que o sistema **faz**, não o que deveria fazer. Se achar um bug, registre-o no nome do teste e decida com o negócio antes de corrigir.
- Para saídas grandes (relatórios, HTML, JSON), use **golden master/snapshot**, cuidando de mascarar datas e ids.
- Cubra os ramos que a mudança toca, não o sistema inteiro.

## Costuras (seams)

Uma costura é um lugar onde dá para trocar o comportamento sem editar o código naquele ponto. Em TypeScript:

- **Costura de objeto**: o colaborador chega por parâmetro ou construtor e o teste passa um dublê. É a preferida.
- **Costura de módulo**: trocar a importação no teste (`vi.mock`, `mock.module` do Bun). Útil para destravar, mas é um passo intermediário; migre para injeção.
- **Costura de configuração/ambiente**: variáveis de ambiente que escolhem a implementação. Use só nas bordas.

## Técnicas para quebrar dependências (as mais usadas)

| Situação | Técnica |
|---|---|
| Construtor cria o colaborador pesado | **Parametrizar construtor**: receba o colaborador, com valor padrão para não quebrar quem chama |
| Método usa um global/singleton | **Extrair e sobrescrever chamada**: mova a chamada para um método protegido e sobrescreva numa subclasse de teste |
| Classe concreta difícil de imitar | **Extrair interface** com só os métodos usados |
| Método estático que acessa infraestrutura | **Envolver o estático** numa instância injetável |
| Código novo dentro de método gigante | **Brotar método/classe (sprout)**: escreva o novo comportamento testado em separado e chame do legado |
| Comportamento antes/depois de um método existente | **Embrulhar método/classe (wrap)**: decorator em volta do original |
| Data/hora, aleatório, UUID | Injete `Relogio`, `GeradorDeId` |

## Regras

- Nunca refatore e mude comportamento no mesmo passo.
- Prefira passos pequenos e mecânicos; faça commit a cada passo verde.
- Aceite um design temporariamente pior (um parâmetro a mais, uma subclasse de teste) para ganhar testes; melhore depois.
- Deixe o trecho tocado melhor do que encontrou, mas não reescreva o sistema.
- Em PL/SQL legado, a costura costuma ser o pacote: isole a regra numa procedure testável com utPLSQL (veja o agente `teste-plsql`).

## Saída esperada

Mostre ao usuário: pontos de mudança e de teste, as dependências que impedem o teste e a técnica escolhida para cada uma, os testes de caracterização escritos (com o comportamento estranho anotado), e só depois a mudança pedida. Rode a suíte antes e depois.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- Michael C. Feathers, *Trabalho Eficaz com Código Legado* (Bookman). Parte I (mecânica da mudança, costuras, ferramentas), parte II (cenários: não consigo colocar a classe num teste, não tenho tempo, preciso mudar um método monstro), parte III (catálogo de técnicas de quebra de dependência). O PDF é digitalizado: cite por tema, não por página.
- Martin Fowler, *Refatoração*. Testes como pré-requisito e refatorações em passos pequenos.

Skills e agentes relacionados: `refatoracao`, `tdd`, `design-patterns`, agente `teste-caracterizacao`.
