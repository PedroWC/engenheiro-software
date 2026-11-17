---
name: modelagem-oracle
description: Use ao modelar tabelas, chaves, índices e constraints no Oracle, mapear agregados DDD para o banco, escrever repositórios em TypeScript com node-oracledb ou revisar SQL e PL/SQL quanto a desempenho e segurança.
---

# Modelagem para Oracle

O banco é um detalhe da arquitetura (Arquitetura Limpa, cap. 30), mas um detalhe que guarda os dados por décadas. Modele o domínio primeiro e então projete o esquema para proteger as invariantes, responder às consultas reais e evoluir com migrações. Os livros de referência **não incluem um livro específico de Oracle**; esta skill combina os princípios de DDD e arquitetura dos livros com práticas de Oracle documentadas pela própria Oracle (links ao final).

## Quando usar

- Criar ou alterar tabelas, chaves, índices, constraints ou sequences.
- Mapear um agregado (skill `arquitetura-ddd`) para tabelas.
- Escrever ou revisar repositórios TypeScript que usam `oracledb`.
- Investigar uma consulta lenta ou revisar PL/SQL.

## 1. Do domínio para o esquema

- **Um agregado, uma unidade de persistência**: a raiz vira a tabela principal; entidades filhas viram tabelas com FK para a raiz e `ON DELETE CASCADE` quando o ciclo de vida for o mesmo. Salve o agregado inteiro numa transação.
- **Entre agregados, só ids**: FK para outro agregado é aceitável para integridade, mas o código não navega por ela; carregue o outro agregado pelo repositório dele.
- **Objetos de valor**: embutidos como colunas na tabela do dono (`VALOR_TOTAL`, `MOEDA`), ou tabela filha sem identidade própria se forem coleções.
- **Linguagem onipresente nos nomes**: tabelas e colunas com os termos do domínio, em português se o domínio fala português. Padronize: singular ou plural, prefixos de contexto (`VND_PEDIDO`), sufixos (`_ID`, `_EM` para datas).
- **Invariantes no banco também**: `NOT NULL`, `CHECK`, `UNIQUE` e FKs são a última linha de defesa; o domínio valida primeiro, o banco garante.

## 2. Tipos e chaves

- Chave primária substituta: `NUMBER GENERATED ALWAYS AS IDENTITY` (12c+) ou `SEQUENCE`. Use chave natural como `UNIQUE`, não como PK, se ela puder mudar.
- Para ids gerados fora do banco (eventos, sistemas distribuídos), `RAW(16)` com UUID.
- Texto: `VARCHAR2(n CHAR)` (semântica de caractere evita surpresas com UTF-8). Atenção: no Oracle, string vazia é `NULL`.
- Dinheiro: `NUMBER(p, s)` com escala fixa, nunca `FLOAT`/`BINARY_DOUBLE`.
- Datas: `DATE` guarda hora até segundos; `TIMESTAMP WITH TIME ZONE` para instantes vindos de vários fusos.
- Booleano: `BOOLEAN` só existe em SQL a partir do 23ai; antes disso, `NUMBER(1) CHECK (X IN (0,1))` ou `CHAR(1) CHECK (X IN ('S','N'))`.
- JSON: tipo `JSON` (21c+) ou `CLOB CHECK (col IS JSON)` para atributos realmente semiestruturados; não use JSON para fugir da modelagem.
- Nomeie constraints (`PK_PEDIDO`, `FK_ITEM_PEDIDO`, `CK_PEDIDO_STATUS`) para mensagens de erro e migrações legíveis.

## 3. Índices e consultas

- Toda FK usada em junção ou exclusão em cascata precisa de índice (evita bloqueios de tabela inteira na filha).
- Crie índices a partir das consultas reais (`WHERE`, `JOIN`, `ORDER BY`), não por antecipação. Índice composto: coluna mais seletiva e usada em igualdade primeiro.
- Função sobre coluna (`UPPER(nome)`, `TRUNC(data)`) desliga o índice comum: use índice baseado em função ou reescreva o predicado (`data >= :ini AND data < :fim`).
- Paginação: `OFFSET :n ROWS FETCH NEXT :m ROWS ONLY` (12c+), com `ORDER BY` determinístico.
- Diagnóstico: `EXPLAIN PLAN` e `DBMS_XPLAN.DISPLAY_CURSOR`; compare linhas estimadas com reais antes de criar índice ou hint.
- Particionamento só para tabelas grandes com critério claro de poda (por data, por exemplo).

## 4. Repositórios em TypeScript (node-oracledb)

- A interface do repositório fica no domínio (`PedidoRepositorio`); a classe `OraclePedidoRepositorio` fica na infraestrutura e é a única que conhece SQL.
- **Sempre bind variables** (`:id`), nunca concatenação: previne SQL injection e reaproveita o plano de execução.
- Use pool de conexões (`oracledb.createPool`) criado no componente Main; libere a conexão em `finally`.
- Transação por caso de uso: `autoCommit: false`, commit no fim do caso de uso, rollback em erro. Uma unidade de trabalho simples pode encapsular isso.
- Inserções em lote com `executeMany`; consultas grandes com `fetchArraySize` ajustado ou `queryStream`.
- Mapeie linha para entidade numa função/classe de mapeamento (Data Mapper), não devolva `rows` cruas para a aplicação.
- Concorrência otimista: coluna `VERSAO NUMBER` incrementada no `UPDATE ... WHERE ID = :id AND VERSAO = :versao`; zero linhas afetadas significa conflito.

```ts
// Ilustrativo: repositório na infraestrutura implementando a porta do domínio
export class OraclePedidoRepositorio implements PedidoRepositorio {
  constructor(private readonly pool: oracledb.Pool) {}

  async buscarPorId(id: PedidoId): Promise<Pedido | null> {
    const conn = await this.pool.getConnection();
    try {
      const r = await conn.execute<PedidoLinha>(
        `SELECT ID, STATUS, VERSAO FROM VND_PEDIDO WHERE ID = :id`,
        { id: id.valor },
        { outFormat: oracledb.OUT_FORMAT_OBJECT },
      );
      return r.rows?.[0] ? PedidoMapper.paraDominio(r.rows[0]) : null;
    } finally {
      await conn.close();
    }
  }
}
```

## 5. PL/SQL e regras de negócio

- Regra de negócio fica no domínio da aplicação por padrão, para ser testável com TDD. Use PL/SQL quando o volume de dados tornar inviável trazê-los para a aplicação, ou quando o sistema legado já concentra a lógica no banco.
- PL/SQL que existir: organize em packages com especificação (interface) e corpo separados, operações em lote (`BULK COLLECT`, `FORALL`) em vez de laço linha a linha, e testes (utPLSQL).
- Triggers só para auditoria ou integridade técnica; regra de negócio em trigger fica invisível para quem lê o código.

## 6. Migrações

- Esquema versionado em scripts (Flyway, Liquibase ou scripts numerados) no mesmo repositório.
- Mudanças compatíveis em passos (expandir e contrair): adicionar coluna nula, preencher, passar a usar, tornar `NOT NULL`, remover a antiga em outra versão.
- DDL no Oracle faz commit implícito: não misture DDL com DML que precise de rollback.

## Checklist de revisão

- [ ] Nomes seguem a linguagem do domínio e o padrão do projeto
- [ ] PK, FKs, `NOT NULL`, `CHECK` e `UNIQUE` refletem as invariantes
- [ ] FKs indexadas; índices justificados por consultas reais
- [ ] Nenhuma concatenação de valores em SQL; todas as entradas por bind
- [ ] Repositório devolve entidades, não linhas; SQL não vaza para casos de uso
- [ ] Transação delimitada por caso de uso; conexões liberadas em `finally`
- [ ] Tipos corretos para dinheiro, datas e texto
- [ ] Migração reversível ou em passos compatíveis

## Fontes

Os livros de referência não incluem um de Oracle. Princípios dos outros livros (resumos, sem cópia de trechos):

- Eric Evans, *Domain-Driven Design Referência*, cap. 2 (agregados, repositórios, fábricas).
- Robert C. Martin, *Arquitetura Limpa*, cap. 30 ("O banco de dados é um detalhe") e cap. 22.
- *NoSQL: Como armazenar os dados de uma aplicação moderna* (Casa do Código), para comparar o modelo relacional com alternativas.

Documentação oficial (confira a versão do seu banco):
- Oracle Database SQL Language Reference: https://docs.oracle.com/en/database/oracle/oracle-database/
- node-oracledb: https://node-oracledb.readthedocs.io/
- Oracle Database Performance Tuning Guide (planos de execução e índices), na mesma documentação.

Skills relacionadas: `arquitetura-ddd`, `revisao-de-codigo`, `tdd`.
