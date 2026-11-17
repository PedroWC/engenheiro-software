---
name: algoritmos-e-complexidade
description: Use ao analisar a complexidade (Big-O) de um código, escolher a estrutura de dados ou o algoritmo para um problema, investigar lentidão de CPU ou memória, ou resolver problemas de algoritmos e entrevistas técnicas. Baseado em Algoritmos (Cormen), Entendendo Algoritmos (Bhargava) e Cracking the Coding Interview (McDowell).
---

# Algoritmos e complexidade

A maior parte dos problemas de desempenho de aplicação vem de I/O (banco, rede), não de algoritmo. Mas quando a CPU ou a memória são o gargalo, quase sempre há uma estrutura de dados errada ou um laço aninhado escondido. Meça primeiro, depois raciocine em Big-O.

## Quando usar

- Um trecho fica lento conforme os dados crescem.
- Escolher entre array, `Map`, `Set`, heap, árvore ou fila.
- Revisar código com laços aninhados, buscas em listas ou ordenações repetidas.
- Treinar ou conduzir uma entrevista técnica (combine com o agente `entrevistador-tecnico`).

## Método

1. **Meça**: perfil (`node --cpu-prof`, `--inspect`, `bun --inspect`) ou benchmark (`mitata`, `tinybench`) com dados de tamanho realista. Confirme que o tempo está no código, não no banco ou na rede.
2. **Identifique o n**: o que cresce? Linhas, usuários, itens por pedido?
3. **Estime a complexidade** de tempo e espaço do trecho atual, incluindo as operações escondidas (`includes`, `indexOf`, `splice`, `shift`, spread dentro de laço são O(n)).
4. **Escolha a estrutura pelo acesso**: o que o código faz com mais frequência (buscar por chave, pegar o menor, inserir no meio, percorrer em ordem)?
5. **Implemente e meça de novo.** Se não melhorou de forma relevante, volte ao código mais simples.

## Ordens de grandeza

| Complexidade | Exemplo | n = 1 milhão |
|---|---|---|
| O(1) | acesso a `Map`/índice de array | instantâneo |
| O(log n) | busca binária, árvore balanceada, heap | ~20 passos |
| O(n) | percorrer uma lista | 1 milhão |
| O(n log n) | boa ordenação (`Array.prototype.sort`) | ~20 milhões |
| O(n²) | laço aninhado sobre a mesma lista | 1 trilhão (inviável) |
| O(2ⁿ), O(n!) | força bruta combinatória | só para n muito pequeno |

## Estrutura pelo acesso

| Acesso dominante | Estrutura em TS |
|---|---|
| Buscar/contar por chave | `Map<K, V>` (não objeto literal com chave dinâmica) |
| Testar pertença, remover duplicatas | `Set<T>` |
| Pegar sempre o menor/maior (agendador, top-k) | heap binário (implemente ou use uma lib) |
| FIFO com muitas remoções do início | fila com índice de cabeça ou deque; evite `shift()` em array grande |
| Dados ordenados com busca por intervalo | array ordenado + busca binária, ou árvore |
| Relações (rotas, dependências) | grafo como lista de adjacência `Map<No, No[]>` |
| Prefixos (autocompletar) | trie |

## Técnicas que resolvem a maioria dos casos

- **Hash para trocar O(n²) por O(n)**: indexe uma das listas num `Map` antes do laço.
- **Ordenar uma vez** e usar busca binária ou dois ponteiros.
- **Janela deslizante** para subarrays contíguos.
- **BFS** para menor caminho sem pesos; **Dijkstra** com heap para pesos positivos.
- **Dividir e conquistar** (merge sort, busca binária) e **programação dinâmica** quando subproblemas se repetem (memoize).
- **Guloso** só quando dá para provar que a escolha local é segura.
- Recursão profunda estoura a pilha em JS: converta para iterativo com pilha explícita.

## Para dados no Oracle

- Não traga milhares de linhas para filtrar ou juntar em memória: o banco faz junção, agregação e ordenação com índices. Um laço com uma consulta por item (N+1) é O(n) idas à rede.
- Leia o plano de execução (`EXPLAIN PLAN`, `DBMS_XPLAN`) antes de culpar o algoritmo da aplicação.

## Entrevistas técnicas

Esclareça o problema com exemplos, diga a solução força bruta e sua complexidade, otimize procurando trabalho repetido ou desnecessário, escreva o código limpo, teste com casos de borda (vazio, um elemento, duplicados, negativos, muito grande).

## Saída esperada

A complexidade atual e a proposta (tempo e espaço), a estrutura escolhida e o porquê, o código, e a medição antes e depois com o tamanho de entrada usado.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- Cormen, Leiserson, Rivest e Stein, *Algoritmos: Teoria e Prática*. Análise assintótica, ordenação, estruturas de dados, programação dinâmica, algoritmos gulosos e de grafos.
- Aditya Y. Bhargava, *Entendendo Algoritmos*. Introdução visual a busca binária, Big-O, recursão, hash, BFS, Dijkstra e programação dinâmica.
- Gayle Laakmann McDowell, *Cracking the Coding Interview*. Big-O na prática, técnicas de otimização e problemas por categoria.
- Hunt e Thomas, *O Programador Pragmático*. Estimar a velocidade dos algoritmos e medir antes de otimizar.

Skills relacionadas: `typescript-node`, `modelagem-oracle`, `redes-e-http`.
