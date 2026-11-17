---
name: heuristicas-de-usabilidade
description: Use ao fazer uma avaliação heurística, percurso cognitivo ou checklist de UX de uma tela ou fluxo, classificar problemas por severidade, ou justificar decisões de interface com princípios (Nielsen, Fitts, Hick, Jakob, carga cognitiva). Baseado em UX e Usabilidade (Caelum) e Introdução e boas práticas em UX Design.
---

# Heurísticas e avaliação de usabilidade

Avaliação heurística é a forma mais barata de achar problemas: um especialista percorre a interface com um conjunto de princípios. Ela **não substitui** teste com usuários (skill `pesquisa-com-usuario`), mas filtra o óbvio antes de gastar o tempo deles.

## As dez heurísticas de Nielsen, com perguntas de verificação

1. **Visibilidade do estado do sistema**: a pessoa sabe onde está, o que está carregando e se a ação deu certo?
2. **Correspondência com o mundo real**: palavras, ícones e ordem fazem sentido para quem usa (não para quem programou)?
3. **Controle e liberdade**: dá para cancelar, voltar, desfazer? Existe saída clara de cada fluxo?
4. **Consistência e padrões**: a mesma coisa tem o mesmo nome, aparência e lugar? Segue as convenções da plataforma (lei de Jakob: as pessoas passam a maior parte do tempo em *outros* sites)?
5. **Prevenção de erros**: a interface impede o erro (opções válidas, padrões, confirmação só para destrutivo) em vez de só reclamar dele?
6. **Reconhecer em vez de lembrar**: opções, histórico e instruções estão visíveis quando necessários?
7. **Flexibilidade e eficiência**: há atalhos, ações em lote e padrões para quem usa muito, sem atrapalhar quem usa pouco?
8. **Estética e design minimalista**: cada elemento compete por atenção; o que não ajuda a tarefa atrapalha?
9. **Ajudar a reconhecer, diagnosticar e recuperar erros**: a mensagem diz o que houve, em linguagem simples, e como resolver?
10. **Ajuda e documentação**: há ajuda contextual onde a dúvida surge?

## Outros princípios úteis

- **Lei de Fitts**: alvos importantes grandes e perto de onde está o cursor ou o polegar.
- **Lei de Hick**: mais opções, decisão mais lenta. Agrupe, ordene por frequência, use padrões sensatos.
- **Carga cognitiva**: informação em pequenas doses, revelação progressiva, um objetivo por tela.
- **Affordance e significantes**: o que é clicável parece clicável; o que não é, não parece (gatilhos invisíveis são um pecado clássico).
- **Opções demais e opções de menos**: o paradoxo da escolha paralisa; opções de menos forçam gambiarras.
- **Princípio do pico e do fim**: a experiência é lembrada pelo pior momento e pelo final. Capriche na confirmação e no erro.

## Checklist rápido de UX (cinco qualidades)

Para cada tela, pergunte se ela é:

- **Simples**: dá para entender em poucos segundos o que fazer?
- **Acionável**: o próximo passo está claro e ao alcance?
- **Inteligente**: o sistema faz o trabalho pesado (preenche, sugere, lembra)?
- **Agradável**: os detalhes (texto, feedback, ritmo) respeitam a pessoa?
- **Relevante**: mostra o que importa para *esta* pessoa *agora*?

## Como conduzir a avaliação

1. **Defina o escopo**: persona, objetivo, tarefas principais (3 a 5) e plataforma.
2. **Avaliadores**: de 3 a 5 pessoas, cada uma sozinha. Um avaliador acha cerca de um terço dos problemas; cinco acham a maioria.
3. **Duas passadas**: uma para sentir o fluxo, outra tela a tela com as heurísticas.
4. **Registre cada problema** com: onde, heurística violada, descrição, evidência (print, `arquivo.tsx:linha`), severidade e sugestão.
5. **Consolide** em uma lista sem duplicatas e classifique.

### Severidade (escala de Nielsen)

| Nota | Significado | Ação |
|---|---|---|
| 0 | Não é problema de usabilidade | — |
| 1 | Cosmético | Corrigir se sobrar tempo |
| 2 | Menor | Baixa prioridade |
| 3 | Maior: atrapalha a tarefa | Alta prioridade |
| 4 | Catástrofe: impede a tarefa | Corrigir antes de lançar |

A severidade combina **frequência**, **impacto** e **persistência** (contornável uma vez ou toda vez?).

## Percurso cognitivo (cognitive walkthrough)

Para tarefas de quem usa pela primeira vez, a cada passo pergunte:
1. A pessoa vai tentar fazer a coisa certa?
2. Ela vai perceber que a ação certa está disponível?
3. Vai associar a ação ao efeito que quer?
4. Depois da ação, vai perceber que progrediu?

## Formato de saída

```markdown
## Escopo
Persona, tarefas avaliadas, telas/arquivos, avaliadores.
## Problemas
| # | Sev. | Heurística | Onde | Problema | Evidência | Sugestão |
## Resumo por heurística
## Pontos fortes
## Próximo passo
Tarefas para um teste rápido com 5 usuários.
```

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 8 (dez heurísticas de Nielsen, outros princípios, padrões de interação) e 9 (Fitts e Hick).
- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 4 (a boa e velha usabilidade), 5 (pequenos detalhes), 9 (pecados de usabilidade, opções demais e de menos, gatilhos invisíveis) e 13 (checklist de UX).

Skills relacionadas: `pesquisa-com-usuario`, `acessibilidade-web`, `formularios-e-microtextos`.
