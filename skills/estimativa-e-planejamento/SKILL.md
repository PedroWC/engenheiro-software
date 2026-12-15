---
name: estimativa-e-planejamento
description: Use ao quebrar um épico em histórias, estimar tamanho (story points, dias ideais, planning poker), priorizar, planejar uma release ou iteração, prever uma data de entrega a partir de velocidade ou throughput (inclusive Monte Carlo), acompanhar o andamento com métricas de fluxo (WIP, lead time, CFD) ou responder a um pedido de prazo. Baseado em Agile Estimating and Planning (Mike Cohn), The Mythical Man-Month (Brooks) e Métricas ágeis (Casa do Código).
---

# Estimativa e planejamento

Uma estimativa é uma previsão com incerteza, não um compromisso. O plano serve para tomar decisões melhores (o que fazer primeiro, o que cortar, quando avisar), e deve ser refeito à medida que o time aprende. Esta skill resume como estimar, planejar e acompanhar o trabalho sem fingir uma precisão que não existe.

## Quando usar

- Alguém pergunta "quanto tempo leva?" ou "dá para entregar até dia X?".
- Quebrar um épico ou um projeto em partes entregáveis.
- Planejar uma release ou uma iteração.
- O projeto está atrasado e há pressão por mais gente ou mais horas.

## Regras

1. **Estimativa é intervalo, com premissas**: "entre 3 e 5 semanas, se a API do parceiro estiver pronta". Um número único esconde o risco.
2. **Separe estimativa de compromisso e de meta**. A meta é do negócio; a estimativa é do time; o compromisso é negociado entre os dois.
3. **Estime tamanho, derive prazo**: o tamanho relativo é mais estável; o prazo vem da velocidade ou do throughput medido (Cohn, cap. 4 e 16).
4. **Quem faz, estima**, em conjunto (Cohn, cap. 6).
5. **Lei de Brooks**: colocar mais gente num projeto atrasado o atrasa ainda mais, por causa de rampa de aprendizado e comunicação (Brooks, cap. 2). Corte escopo antes de aumentar o time.
6. **Diga "não sei" ou "não dá"** em vez de prometer um prazo irreal; ofereça opções (menos escopo, mais tempo, outra ordem).

## Quebrar o trabalho (Cohn, cap. 12)

Divida histórias grandes pelo caminho do valor, nunca por camada técnica:
- por fluxo: caminho feliz primeiro, exceções depois;
- por regra de negócio: uma regra por vez;
- por dado ou variação: um tipo de pagamento, depois os outros;
- por operação: consultar antes de criar, criar antes de editar;
- por qualidade: funciona primeiro, desempenho depois (com o critério explícito).

Cada parte deve ser entregável e testável (INVEST). Uma história que não cabe numa iteração ainda está grande demais.

## Técnicas de estimativa (Cohn, cap. 4 a 8)

| Técnica | Como | Quando |
|---|---|---|
| Story points | tamanho relativo numa escala (1, 2, 3, 5, 8, 13) comparando com histórias de referência | time estável com histórico |
| Dias ideais | dias de trabalho sem interrupção, depois convertidos | time novo ou conversa com o negócio |
| Planning poker | cada um mostra a carta ao mesmo tempo; os extremos explicam; repete | para evitar ancoragem |
| Afinidade / T-shirt | agrupar muitos itens por tamanho rapidamente | backlog grande, visão de release |
| Sem estimativa (#NoEstimates) | contar itens de tamanho parecido e usar throughput | itens bem fatiados e fluxo estável |

Reestime só quando o entendimento do tamanho mudou, não porque a história demorou (Cohn, cap. 7).

## Priorizar (Cohn, cap. 9 a 11)

Considere valor, custo, risco e aprendizado. Faça cedo o que é arriscado e valioso; deixe para depois o que é barato de adiar. Ordem explícita no backlog: dois itens nunca têm a mesma prioridade.

## Planejar a release e a iteração (Cohn, cap. 13 a 18)

- **Release**: tamanho total do escopo dividido pela velocidade, em faixa (velocidade baixa e alta do histórico). Inclua um *buffer* para a incerteza (cap. 17) e dependências entre times (cap. 18).
- **Iteração**: o time escolhe as histórias do topo até a capacidade e quebra em tarefas.
- **Duração da iteração**: curta o bastante para gerar retorno frequente e manter o ritmo (cap. 15).
- Quando não há histórico, faça uma ou duas iterações e só então projete.

## Previsão com métricas de fluxo (Métricas ágeis, cap. 2 a 6)

- **WIP** (trabalho em progresso): limitar o WIP reduz o lead time e expõe gargalos (cap. 2).
- **Lead time** (do pedido à entrega) e **cycle time** (do início do trabalho à entrega): use percentis, não média; "85% dos itens saem em até 6 dias" é uma promessa melhor (cap. 3).
- **Throughput**: itens entregues por semana; base para previsão (cap. 4).
- **CFD** (diagrama de fluxo cumulativo): faixas que engordam mostram filas e gargalos (cap. 5).
- **Monte Carlo**: simule milhares de futuros sorteando throughputs semanais do histórico e responda com probabilidade: "70% de chance de terminar até 15/03, 90% até 29/03" (cap. 6).

```ts
// Previsão de semanas para terminar N itens, a partir do throughput semanal histórico
export function preverSemanas(historico: readonly number[], itens: number, simulacoes = 10_000): number[] {
  if (historico.length === 0 || historico.every(t => t === 0)) throw new Error('histórico sem entregas');
  const resultados: number[] = [];
  for (let i = 0; i < simulacoes; i++) {
    let restantes = itens;
    let semanas = 0;
    while (restantes > 0) {
      restantes -= historico[Math.floor(Math.random() * historico.length)];
      semanas++;
    }
    resultados.push(semanas);
  }
  return resultados.sort((a, b) => a - b);
}
// percentil 85: preverSemanas(h, 40)[Math.floor(0.85 * 10_000)]
```

## Acompanhar e comunicar (Cohn, cap. 19 a 21)

- Burn-up mostra entregue e escopo total no mesmo gráfico; mudanças de escopo ficam visíveis.
- Atualize a previsão a cada iteração e comunique cedo quando a data provável se mover.
- Ao comunicar, mostre a faixa, a confiança e as premissas; nunca só a data otimista.

## Armadilhas (Brooks)

- Otimismo do programador: tudo parece pronto até a integração.
- Homem-mês como unidade: pessoas e meses não são intercambiáveis (cap. 2).
- Efeito do segundo sistema: a segunda versão tende a ganhar tudo o que ficou de fora da primeira (cap. 5).
- Planeje jogar um fora: o primeiro desenho de algo novo costuma ser descartado; trate como protótipo (cap. 11).
- Estimar só a codificação: projeto, testes, integração e documentação levam a maior parte do tempo; use dados de projetos parecidos (cap. 8).
- O atraso chega um dia de cada vez: marcos concretos e verificáveis mostram o deslize cedo, enquanto ainda dá para agir (cap. 14).

## Checklist

- [ ] Épico quebrado em histórias pequenas, entregáveis e testáveis
- [ ] Estimativa em faixa, com premissas e riscos escritos
- [ ] Prazo derivado de velocidade ou throughput medidos, não de desejo
- [ ] Backlog com ordem explícita de prioridade
- [ ] WIP limitado e lead time medido em percentis
- [ ] Previsão revisada a cada iteração e comunicada com nível de confiança
- [ ] Atraso tratado primeiro com corte de escopo, não com mais gente

## Fontes

Resumos e paráfrases; consulte os livros para os exemplos completos. As obras têm direitos autorais e não devem ser copiadas.

- Mike Cohn, *Agile Estimating and Planning* (Prentice Hall). Cap. 1 a 3 (por que planejar e por que o planejamento falha), 4 a 8 (story points, dias ideais, planning poker, reestimar), 9 a 12 (priorização e divisão de histórias), 13 a 18 (release, iteração, velocidade, buffers, vários times), 19 a 21 (acompanhar e comunicar).
- Frederick P. Brooks, *The Mythical Man-Month* (Addison-Wesley). Edição original, sem o ensaio "No Silver Bullet". Cap. 2 ("The Mythical Man-Month"), 5 ("The Second-System Effect"), 8 ("Calling the Shot"), 11 ("Plan to Throw One Away"), 14 ("Hatching a Catastrophe").
- *Métricas ágeis: Obtenha melhores resultados em sua equipe* (Casa do Código). Cap. 2 (WIP), 3 (lead time e cycle time), 4 (throughput), 5 (CFD), 6 (burnup, cenários e Monte Carlo).
- *Agile: Desenvolvimento de Software com Entregas Frequentes e Foco no Valor de Negócio* (Casa do Código).

Skills relacionadas: `ci-cd`, `wireframe-e-prototipo`, `tdd`, `praticas-xp`.
