---
name: pesquisa-com-usuario
description: Use ao planejar ou sintetizar pesquisa com usuários (entrevistas, personas, cenários, jornada, card sorting, teste de usabilidade, teste A/B, métricas de UX, design sprint) ou ao decidir qual método responde a uma dúvida de produto. Baseado em UX e Usabilidade (Caelum), Introdução e boas práticas em UX Design e Sprint (Jake Knapp).
---

# Pesquisa com usuário

Pesquisa existe para reduzir o risco de construir a coisa errada. Comece pela **pergunta** que precisa de resposta; o método vem depois. Produto que ninguém usa quase sempre nasceu de uma solução sem problema.

## Escolha do método

| Pergunta | Método | Tipo |
|---|---|---|
| Quem são, o que tentam fazer, o que dói? | Entrevista, observação de contexto | Qualitativo, atitudinal |
| Como organizam mentalmente o conteúdo? | Card sorting (aberto/fechado), tree testing | Arquitetura de informação |
| Conseguem completar a tarefa nesta tela? | Teste de usabilidade moderado | Qualitativo, comportamental |
| Qual versão converte mais? | Teste A/B, análise de funil | Quantitativo, comportamental |
| Quão satisfeitos estão? | Questionário SUS, NPS, CSAT | Quantitativo, atitudinal |
| Vale construir isto? | Design sprint, protótipo + 5 entrevistas | Validação rápida |

Combine: o quantitativo diz **o quê** e **quanto**; o qualitativo diz **por quê**.

## Entrevistas

- Roteiro com objetivo, aquecimento, perguntas abertas sobre **comportamento passado** ("Me conta a última vez que você...") e encerramento.
- Não pergunte se a pessoa usaria uma função (ela vai dizer que sim). Não induza ("Você não acha que seria melhor...?").
- Silêncio é ferramenta; "por quê?" e "como assim?" também.
- Grave com consentimento (LGPD: diga para que serve, por quanto tempo fica guardado e como apagar). Anonimize na síntese.
- 5 a 8 entrevistas por perfil costumam revelar os padrões principais.

### Recrutamento
Defina critérios de inclusão e exclusão pelo comportamento (usa o sistema X por semana), não só pela demografia. Evite colegas e amigos. Ofereça incentivo e preveja faltas (recrute 20% a mais).

## Síntese

1. Transcreva notas em post-its (uma observação por nota).
2. **Mapa de afinidade**: agrupe por padrão, nomeie os grupos.
3. Transforme padrões em **insights** ("Supervisores conferem pedidos no celular entre visitas porque...") e insights em **oportunidades** ("Como poderíamos...?").
4. Separe evidência de interpretação; cite quantos participantes disseram ou fizeram aquilo.

## Personas, cenários e tarefas

- **Persona** representa um padrão de **objetivos e comportamentos** encontrado na pesquisa, não um estereótipo demográfico. Inclua objetivos, frustrações, contexto de uso e nível de habilidade. De 1 a 3 personas primárias bastam.
- **Persona ad hoc / proto-persona**: hipótese da equipe, marcada como tal, a validar.
- **Modelo mental** e **cenário**: a história de como a persona alcança o objetivo hoje e como alcançaria com o produto.
- **Análise e fluxo de tarefas**: passos, decisões e exceções; daí saem requisitos e histórias de usuário ("Como <persona>, quero <ação> para <benefício>") com critérios de aceite.
- **Mapa de jornada**: etapas, ações, pensamentos, emoções e pontos de contato; destaque os momentos de dor.

## Teste de usabilidade

1. Defina objetivos e **métricas**: taxa de sucesso, tempo na tarefa, erros, satisfação (SEQ por tarefa, SUS no fim).
2. Escreva 3 a 6 **tarefas realistas** sem dar a resposta ("Você quer remarcar a entrega para sexta", não "Clique em Remarcar").
3. Protocolo de **pensar em voz alta**; o facilitador não ajuda, só pergunta "o que você esperava?".
4. **Cinco usuários por rodada** acham a maior parte dos problemas graves; é melhor fazer várias rodadas pequenas entre iterações que uma grande no fim.
5. Papéis: facilitador, anotador, observadores da equipe (assistir muda opiniões mais que qualquer relatório).
6. Relatório: problemas com severidade, frequência (3 de 5), trechos de vídeo e recomendação.

Teste remoto não moderado (Maze, Useberry) escala bem para tarefas simples; moderado é melhor para entender o porquê.

## Teste A/B e números

- Uma hipótese, uma métrica principal, uma métrica de guarda (ex.: devoluções).
- Calcule o tamanho de amostra antes; rode por ciclos completos de semana; não pare quando "deu significância" (ver skill `dados-e-estatistica`).
- Números mostram o que acontece; combine com pesquisa qualitativa para entender por quê.

## Design sprint (5 dias)

Para decisões grandes com prazo curto, com um **Decisor** e um time de até 7 pessoas:
1. **Mapear** o problema e escolher um alvo (com perguntas aos especialistas).
2. **Esboçar** soluções individualmente (sem brainstorm em grupo).
3. **Decidir** com votação silenciosa e a palavra final do Decisor; montar o storyboard.
4. **Prototipar** uma fachada realista em um dia (qualidade "na medida").
5. **Testar** com cinco clientes e procurar padrões.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 2 (design centrado no usuário), 3 (time e projeto, gamestorming), 4 (pesquisa, entrevistas, card sorting, recrutamento), 5 (personas), 6 (modelo mental, cenários, tarefas, histórias) e 11 (testes de usabilidade).
- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 2.4 (pesquisa e validação), 8 (testar com usuários, testes A/B), 11 (produtos que ninguém usa) e 12 (priorização).
- *Sprint* (Jake Knapp). O método de cinco dias e o teste com cinco clientes.
- Apoio: *Direto ao Ponto* (Casa do Código) e *A Startup Enxuta* (Eric Ries) para hipóteses e MVP.

Skills relacionadas: `heuristicas-de-usabilidade`, `wireframe-e-prototipo`, `dados-e-estatistica`, `bdd`.
