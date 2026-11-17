---
name: nosql
description: Use ao decidir entre banco relacional (Oracle) e NoSQL, ao escolher o tipo de NoSQL (documento, chave-valor, colunar, grafo), ao modelar coleções e documentos no MongoDB, ou ao avaliar uma arquitetura de big data. Baseado em NoSQL (Casa do Código), MongoDB (Casa do Código) e Big Data (Casa do Código).
---

# NoSQL e quando sair do relacional

O padrão do projeto é o Oracle. NoSQL entra quando um requisito concreto (forma dos dados, escala, latência, flexibilidade de esquema) não é bem atendido pelo relacional, e não por moda. Esta skill ajuda a tomar essa decisão e, quando ela for tomada, a modelar pelo padrão de acesso.

## Quando usar

- Alguém propõe MongoDB, Redis, Cassandra, DynamoDB ou Neo4j para um caso novo.
- Os dados são muito variáveis por registro, ou o volume de escrita/leitura é extremo.
- Modelar coleções, documentos e índices no MongoDB.
- Planejar um pipeline de dados grandes (ingestão, processamento, análise).

## Decidindo

Fique no Oracle quando:
- Há transações que envolvem várias entidades e precisam de consistência forte.
- O modelo é estável e muito relacionado, com consultas ad hoc e relatórios.
- O Oracle já resolve: colunas `JSON` (21c+ tem o tipo nativo), *JSON Relational Duality* (23ai), particionamento, índices de texto.

Considere NoSQL quando:

| Necessidade | Tipo | Exemplos |
|---|---|---|
| Agregado lido e gravado inteiro, esquema variável | Documento | MongoDB, Couchbase |
| Cache, sessão, contador, fila leve, baixíssima latência | Chave-valor | Redis, DynamoDB |
| Escrita massiva distribuída, séries temporais | Colunar (wide-column) | Cassandra, ScyllaDB |
| Relações profundas e caminhos (recomendação, fraude) | Grafo | Neo4j |
| Busca textual com relevância | Motor de busca | OpenSearch/Elasticsearch |

Lembre do **teorema CAP** e do PACELC: sob partição de rede, escolhe-se consistência ou disponibilidade; mesmo sem partição, troca-se latência por consistência. Saiba qual garantia o banco escolhido dá (consistência eventual, *read concern*, *write concern*) e se ela atende ao negócio.

**Persistência poliglota** (cada contexto com o banco que lhe serve) aumenta o custo operacional: cada banco a mais é backup, monitoramento, segurança e conhecimento do time a mais.

## Modelagem de documentos (MongoDB)

1. **Comece pelas consultas**, não pelas entidades: liste os acessos (quem lê, com que filtro, com que frequência) e modele para eles.
2. **Embutir x referenciar**: embuta o que é lido junto, pertence ao pai e tem cardinalidade limitada (itens de um pedido). Referencie o que cresce sem limite, é compartilhado ou muda independentemente (cliente de um pedido).
3. O documento é o **agregado** do DDD: a atomicidade nativa é por documento. Transações multi-documento existem, mas se você precisa delas sempre, o modelo provavelmente está errado (ou o caso é relacional).
4. Duplicação controlada é aceitável para leitura; defina quem é a fonte da verdade e como a cópia é atualizada.
5. Limite de 16 MB por documento: arrays que crescem sem limite são um erro de modelagem.
6. Índices para cada consulta frequente (compostos seguindo igualdade, ordenação, intervalo); confira com `explain()`.
7. Valide o esquema mesmo sem esquema obrigatório: `$jsonSchema` no banco e Zod na aplicação.
8. Versione o formato do documento (`versaoEsquema`) para migrar aos poucos.

## Big data

- Separe ingestão, armazenamento, processamento e consumo. Comece pelo que precisa ser respondido e com que latência (lote x streaming).
- Dados brutos imutáveis num *data lake* (objeto, formato colunar como Parquet), processamento reproduzível a partir deles.
- Use o tamanho real dos dados para decidir: muita coisa chamada de big data cabe num Oracle bem particionado ou num banco analítico.

## Em TypeScript

- Repositório por agregado com a mesma interface que teria no Oracle; o domínio não importa o driver.
- Tipos do documento separados dos tipos de domínio, com mapeamento explícito.
- Redis como cache: chave versionada, TTL sempre, e invalidação definida antes de usar.

## Saída esperada

Para uma decisão: requisitos que motivam, opção relacional considerada, banco escolhido, garantias de consistência e custo operacional. Para um modelo: lista de consultas, documentos de exemplo em JSON, decisões de embutir/referenciar e índices.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *NoSQL: Como armazenar os dados de uma aplicação moderna* (Casa do Código). Tipos de bancos NoSQL, CAP e critérios de escolha.
- *MongoDB: Construa novas aplicações com novas tecnologias* (Casa do Código). Documentos, consultas, índices e modelagem. Parte do PDF é digitalizada.
- *Big Data: Técnicas e tecnologias para extração de valor dos dados* (Casa do Código). Arquiteturas e ferramentas de dados em larga escala.

Skills relacionadas: `modelagem-oracle`, `arquitetura-ddd`, `dados-e-estatistica`.
