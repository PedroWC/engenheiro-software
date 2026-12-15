---
name: praticas-xp
description: Use ao adotar ou melhorar práticas de Extreme Programming no time ou numa sessão de trabalho, como programação em par ou em grupo (mob/ensemble), TDD em par com troca de papéis (ping-pong), propriedade coletiva do código, integração contínua como hábito, releases pequenas, design simples, jogo do planejamento e ritmo sustentável. Baseado em Extreme Programming Explained (Kent Beck), eXtreme Programming (Casa do Código), Clean Agile (Robert C. Martin) e Agile (Casa do Código).
---

# Práticas de XP

XP leva ao extremo o que funciona: se revisar código é bom, revise o tempo todo (par); se testar é bom, teste antes (TDD); se integrar é bom, integre várias vezes ao dia. As práticas se apoiam umas nas outras, por isso valem mais juntas.

## Quando usar

- O time quer melhorar a qualidade sem aumentar a burocracia.
- Conhecimento concentrado em uma pessoa ("só o fulano mexe nisso").
- Pull requests ficam dias esperando revisão.
- A pessoa pede para o Claude trabalhar "em par" com ela.

## Valores, em uma linha cada

Comunicação, simplicidade, feedback, coragem e respeito. Quando uma prática não couber no contexto, adapte mantendo o valor que ela serve.

## Programação em par

- **Papéis:** quem digita (*driver*) pensa no passo atual; quem navega (*navigator*) pensa no rumo, nos testes que faltam e nos riscos. Troquem a cada 15 a 30 minutos ou a cada ciclo de TDD.
- **Ping-pong com TDD:** A escreve um teste que falha; B faz passar e escreve o próximo teste; A faz passar; e assim por diante. Refatorem juntos com o verde.
- **Quando parear:** código crítico, tarefa difícil, alguém novo no módulo, bug que ninguém entende. Tarefa mecânica e já conhecida pode ser feita sozinho.
- **Remoto:** compartilhamento de editor (Live Share, JetBrains Code With Me) ou de tela, com câmera ligada e pausas combinadas.
- **Pareando com o Claude:** a pessoa é o navegador e decide o rumo; o Claude faz passos pequenos, um teste por vez, explica o que vai fazer antes de fazer e para quando a direção não estiver clara. Ou o contrário: a pessoa digita e o Claude navega, propondo o próximo teste e apontando riscos, sem tomar o teclado.

## Programação em grupo (mob/ensemble)

Todo o time na mesma tarefa, um computador, um digitador que troca a cada poucos minutos (cronômetro). Útil para decisões de design, código muito crítico e para espalhar conhecimento rápido. Caro como rotina para tarefas simples.

## Práticas de engenharia

| Prática | Em poucas palavras | Sinal de que falta |
|---|---|---|
| TDD | Teste antes, passos pequenos (skill `tdd`) | Testes escritos no fim ou nunca |
| Integração contínua | Todos integram na linha principal pelo menos uma vez por dia, com build verde | Branches de semanas, merges dolorosos |
| Build de 10 minutos | Build e testes rodam em até 10 min | Ninguém roda os testes antes de subir |
| Design simples | Passa nos testes, revela a intenção, sem duplicação, com o mínimo de elementos | Abstrações para necessidades futuras |
| Refatoração contínua | Melhorar o design a cada passo verde (skill `refatoracao`) | "Sprint de refatoração" |
| Propriedade coletiva | Qualquer pessoa pode melhorar qualquer parte | Áreas com dono único |
| Padrão de código | Formatação e convenções automáticas (lint, formatter) | Discussões de estilo em revisão |
| Releases pequenas | Entregar valor em produção com frequência | Releases trimestrais com medo |

Integração contínua é a prática, não a ferramenta: um pipeline rodando em branches longas não é integração contínua. Para o pipeline em si, veja a skill `ci-cd`; para o fluxo de branches curtas, `git-fluxo`.

## Práticas de planejamento e de time

- **Jogo do planejamento:** o negócio escolhe o que vem primeiro; o time diz quanto custa. Histórias pequenas, que cabem em poucos dias (skill `estimativa-e-planejamento`).
- **Cliente presente:** alguém que decide sobre o produto disponível para responder dúvidas no mesmo dia.
- **Ciclo semanal e trimestral:** planejar a semana; revisar o rumo no trimestre.
- **Folga:** reserve uma parte da iteração para imprevistos e melhorias; prometa menos para cumprir sempre.
- **Ritmo sustentável:** horas extras constantes aumentam defeitos. Se precisar de hora extra duas semanas seguidas, o plano está errado.
- **Ambiente informativo:** quadro, build e métricas visíveis para todos.

## Como introduzir no time

1. Escolha uma dor concreta e uma prática que a ataque (PRs parados → par em vez de revisão posterior).
2. Combine um experimento de 2 a 4 semanas com um critério de sucesso.
3. Avalie na retrospectiva (agente `facilitador-de-retrospectiva`) e decida manter, ajustar ou largar.
4. Uma prática nova por vez.

## Saída esperada

Para uma sessão em par: o combinado (papéis, tempo de troca, objetivo da sessão) e a lista de testes a seguir. Para o time: diagnóstico das práticas atuais com evidência (tamanho e idade dos PRs, frequência de merge na principal, duração do build) e um experimento proposto com critério de sucesso.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Extreme Programming Explained: Embrace Change* (Kent Beck). Valores, princípios e práticas primárias e derivadas de XP.
- *eXtreme Programming: Práticas para o dia a dia no desenvolvimento ágil de software* (Casa do Código). As práticas de XP aplicadas, em português.
- *Clean Agile: Back to Basics* (Robert C. Martin). Práticas técnicas e de negócio do ágil original.
- *Agile: Desenvolvimento de Software com Entregas Frequentes e Foco no Valor de Negócio* (Casa do Código). Entregas frequentes e valor de negócio.

Skills e agentes relacionados: `tdd`, `refatoracao`, `ci-cd`, `git-fluxo`, `estimativa-e-planejamento`, agentes `planejador-agil`, `lider-tecnico` e `facilitador-de-retrospectiva`.
