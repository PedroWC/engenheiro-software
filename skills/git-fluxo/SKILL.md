---
name: git-fluxo
description: Use ao definir ou seguir o fluxo de branches de um time, escrever commits e mensagens, preparar e revisar pull requests, resolver conflitos de merge ou rebase, ou recuperar trabalho perdido com o Git. Baseado em Controlando Versões com Git e GitHub (Casa do Código) e Entrega Contínua (Humble e Farley).
---

# Fluxo com Git

O histórico do Git é documentação: deve contar por que o código mudou, em passos que dá para revisar e reverter. O fluxo de branches deve manter a `main` sempre pronta para produção.

## Quando usar

- Começar uma tarefa (criar branch), terminar (abrir PR) ou integrar (merge/rebase).
- Escrever mensagens de commit ou dividir um trabalho grande em commits.
- Resolver conflitos ou desfazer algo (commit errado, branch apagada, rebase que deu errado).
- Definir o fluxo de um projeto novo.

## Fluxo recomendado: trunk-based com branches curtas

- `main` é protegida, sempre verde e implantável. Ninguém faz push direto.
- Cada tarefa numa branch curta (`feat/calculo-frete`, `fix/arredondamento-icms`), que vive horas ou poucos dias.
- Integre com a `main` pelo menos uma vez por dia; trabalho incompleto entra desligado por *feature flag*.
- O CI roda em cada push e no PR; o merge só acontece com CI verde e revisão.
- Git Flow (develop, release, hotfix) só se houver várias versões mantidas em paralelo; ele atrasa a integração.

## Commits

1. **Pequenos e atômicos**: uma mudança lógica por commit, que compila e passa nos testes.
2. **Não misture** refatoração, formatação e mudança de comportamento no mesmo commit.
3. **Mensagem** no padrão Conventional Commits, em português ou inglês (siga o projeto):

```
fix(frete): arredonda o ICMS por item, não pelo total

O cálculo pelo total divergia da nota fiscal em pedidos com
muitos itens. A SEFAZ exige o arredondamento por item.

Refs: #123
```

   - Título no imperativo, até ~72 caracteres, com tipo (`feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`, `ci`) e escopo.
   - Corpo explica **o porquê** e o contexto; o "o quê" está no diff.
   - `BREAKING CHANGE:` no rodapé quando quebra compatibilidade.
4. Nunca versione segredos, `.env`, binários gerados ou `node_modules`. Se um segredo vazou, **revogue-o**; apagar do histórico não basta.

## Pull requests

- Pequenos (até ~400 linhas alteradas), com um objetivo. PR grande vira vários.
- Descrição: o problema, a solução, como testar, riscos e prints quando houver UI.
- Antes de pedir revisão: rebase na `main` atualizada, CI verde, autorrevisão do diff.
- Na revisão, comente sobre o código, não sobre a pessoa; diferencie bloqueante de sugestão.
- Estratégia de merge do projeto: *squash* para PRs com commits de trabalho, *rebase merge* quando os commits já estão bem divididos.

## Conflitos

1. `git fetch` e atualize a branch com `git rebase origin/main` (branch só sua) ou `git merge origin/main` (branch compartilhada).
2. Para cada arquivo em conflito, entenda as **duas** intenções antes de escolher; muitas vezes a resposta combina as duas.
3. Rode os testes depois de resolver; conflito resolvido que não compila é comum.
4. `git rerere` ajuda quando o mesmo conflito se repete.
5. Conflitos frequentes indicam branches longas demais ou arquivos que concentram responsabilidades.

## Regras de segurança

- **Nunca reescreva histórico compartilhado** (`push --force` em `main` ou em branch de outra pessoa). Na sua branch, use `--force-with-lease`.
- Antes de comandos destrutivos (`reset --hard`, `clean -fd`, `checkout -- .`), confira com `git status` e `git stash` o que for importante.
- Quase nada se perde: `git reflog` mostra onde a `HEAD` esteve e permite voltar a um commit "perdido".
- Desfazer algo já publicado: `git revert`, não `reset`.
- `git bisect` para achar o commit que introduziu um bug, combinado com um teste automatizado.

## Saída esperada

Comandos exatos na ordem, com o que cada um faz, as mensagens de commit propostas, e um aviso explícito antes de qualquer comando que reescreva histórico ou descarte mudanças.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Controlando Versões com Git e GitHub* (Casa do Código). Fundamentos, branches, merge e rebase, repositórios remotos, GitHub e pull requests.
- Jez Humble e David Farley, *Entrega Contínua*. Integração contínua, desenvolvimento na linha principal e os custos de branches longas.

Skills relacionadas: `ci-cd`, `revisao-de-codigo`.
