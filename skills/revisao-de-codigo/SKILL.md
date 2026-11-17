---
name: revisao-de-codigo
description: Use ao revisar um diff, pull request ou arquivo quanto a correção, clareza, design orientado a objetos, testes, arquitetura e acesso a dados, entregando achados priorizados com sugestão concreta. Baseado em Código Limpo, Refatoração, Arquitetura Limpa, GoF e TDD.
---

# Revisão de código

Uma revisão serve para encontrar defeitos antes da produção e para manter o design saudável. Ela não serve para impor gosto pessoal. Revise em ordem de impacto: primeiro o que quebra, depois o que vai dificultar a próxima mudança, por último o estilo. Esta skill organiza a revisão e aponta para as skills e livros que aprofundam cada tema.

## Quando usar

- O usuário pede para revisar um PR, um diff, um commit ou um arquivo.
- Antes de propor um commit com mudanças grandes feitas por você.

## Processo

1. **Entenda a intenção**: leia a descrição do PR, o issue ou pergunte. Uma revisão sem saber o objetivo avalia o código errado.
2. **Rode o que puder**: testes, `tsc --noEmit`, linter. Achados de ferramenta não precisam de discussão manual.
3. **Leia os testes primeiro**: eles dizem o comportamento esperado e revelam o que falta cobrir.
4. **Percorra o diff** com o checklist abaixo, na ordem das seções.
5. **Classifique** cada achado e escreva o relatório no formato de saída.

## Checklist, por ordem de prioridade

### 1. Correção e segurança (bloqueia o merge)
- Lógica faz o que a intenção diz? Casos de borda: vazio, nulo, zero, negativo, limites, duplicados, concorrência.
- Erros tratados ou propagados de forma explícita; nenhum `catch` vazio; `Promise` sem `await` ou sem tratamento.
- Entradas externas validadas na fronteira; SQL sempre com bind variables (skill `modelagem-oracle`); nada de segredos no código ou em logs.
- Transações e recursos (conexões, arquivos) liberados em `finally`.

### 2. Testes (bloqueia se faltar para regra nova)
- Regra de negócio nova ou bug corrigido tem teste que falharia sem a mudança (skill `tdd`).
- Testes isolados, determinísticos, com nomes que descrevem comportamento.
- Mocks só para colaboradores com efeito colateral.

### 3. Design e arquitetura
- **Regra da dependência** respeitada: domínio não importa infraestrutura; SQL e HTTP ficam nos adaptadores (skill `arquitetura-ddd`).
- **SOLID**: classe com mais de um motivo de mudança (SRP); `switch` por tipo que vai crescer (OCP, Strategy); subclasse que quebra contrato do pai (LSP); interface grande demais (ISP); dependência de classe concreta volátil (DIP).
- **Modelo do domínio**: comportamento junto dos dados (evitar modelo anêmico); invariantes protegidas na entidade ou agregado; objetos de valor no lugar de primitivos.
- **Padrões** usados para uma força real, não por antecipação.

### 4. Legibilidade e maus cheiros (Fowler, cap. 3; Código Limpo)
- Nomes revelam intenção; funções pequenas e com um nível de abstração; poucos parâmetros, sem flags booleanas.
- Maus cheiros: duplicação, função longa, inveja de recursos, obsessão por primitivos, generalidade especulativa, comentários que explicam o *quê*. Sugira a refatoração do catálogo (skill `refatoracao`).
- Código morto, logs de depuração e `TODO` sem dono removidos.

### 5. TypeScript (Node/Bun)
- Sem `any` implícito ou explícito sem justificativa; prefira `unknown` + estreitamento.
- Tipos de domínio expressivos (uniões discriminadas para estados, `readonly` para imutáveis).
- `async`/`await` consistente; nada de bloquear o event loop com trabalho pesado síncrono.
- Importações respeitam as camadas; sem dependências circulares.

### 6. Estilo (não bloqueia)
- O que o formatador/linter não pega e o projeto padronizou. Se não há padrão, não abra discussão.

## Classificação dos achados

- **Bloqueante**: defeito, risco de segurança, perda de dados, teste ausente para regra nova.
- **Importante**: problema de design que vai custar caro na próxima mudança.
- **Sugestão**: melhoria de clareza; o autor decide.
- **Elogio**: aponte o que ficou bom; reforça o padrão desejado.

## Formato de saída

```
Resumo: <1 a 3 frases: o PR faz o que promete? pode ir com ajustes?>

Bloqueantes
- arquivo.ts:42 — <problema> . Por quê: <consequência concreta> . Sugestão: <mudança ou trecho>

Importantes
- ...

Sugestões
- ...

Pontos positivos
- ...
```

Cada achado tem local exato, o porquê em termos de consequência (não "não gosto") e uma sugestão aplicável. Cite o princípio ou mau cheiro pelo nome para o autor poder estudá-lo nas fontes abaixo.

## Fontes

Resumos e paráfrases; consulte os livros para a argumentação completa. As obras têm direitos autorais e não devem ser copiadas.

- Robert C. Martin, *Código Limpo* (escaneado). Nomes significativos, funções, comentários, tratamento de erro.
- Martin Fowler, *Refatoração*, 2ª ed., cap. 3 (maus cheiros).
- Robert C. Martin, *Arquitetura Limpa*, caps. 7 a 11 (SOLID) e 22 (regra da dependência).
- Erich Gamma et al., *Padrões de Projetos* (GoF).
- Kent Beck, *TDD*.
- Robert C. Martin, *O Codificador Limpo* (conduta ao revisar e ser revisado).

Skills relacionadas: `refatoracao`, `tdd`, `arquitetura-ddd`, `modelagem-oracle`.
