# Oracle com TypeScript (node-oracledb)

Confirme a versão do driver e da documentação oficial antes de usar APIs
específicas; os exemplos seguem o `node-oracledb` 6.x em modo Thin (sem
Instant Client).

## Pool de conexões (infra)

```ts
import oracledb from 'oracledb';

oracledb.outFormat = oracledb.OUT_FORMAT_OBJECT;
oracledb.fetchAsString = [oracledb.NUMBER]; // evita perder precisão em NUMBER grande

export async function createPool() {
  return oracledb.createPool({
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    connectString: process.env.DB_CONNECT_STRING, // host:1521/serviço
    poolMin: 2,
    poolMax: 10,
    poolIncrement: 1,
  });
}
```
Crie um único pool na raiz da aplicação e feche com `pool.close(10)` no
desligamento.

## Repositório

```ts
export class OracleCustomerRepository implements CustomerRepository {
  constructor(private readonly pool: oracledb.Pool) {}

  async byId(id: CustomerId): Promise<Customer | null> {
    const conn = await this.pool.getConnection();
    try {
      const r = await conn.execute<CustomerRow>(
        `SELECT id, name, email, created_at FROM customers WHERE id = :id`,
        { id: id.value },
      );
      const row = r.rows?.[0];
      return row ? CustomerMapper.toDomain(row) : null;
    } finally {
      await conn.close(); // devolve ao pool
    }
  }
}
```
O repositório devolve objetos de domínio; o `Mapper` converte linha
(`ID`, `NAME`, colunas em maiúsculas) para entidade e vice-versa.

## Transações (Unit of Work)

`autoCommit` é falso por padrão. Quem controla a transação é o caso de uso,
não o repositório:

```ts
export class OracleUnitOfWork implements UnitOfWork {
  constructor(private readonly pool: oracledb.Pool) {}
  async run<T>(work: (conn: oracledb.Connection) => Promise<T>): Promise<T> {
    const conn = await this.pool.getConnection();
    try {
      const result = await work(conn);
      await conn.commit();
      return result;
    } catch (e) {
      await conn.rollback();
      throw e;
    } finally {
      await conn.close();
    }
  }
}
```
Repositórios que participam da transação recebem a conexão (ou um contexto)
em vez de pegar uma nova do pool.

## Regras

- **Sempre bind variables** (`:nome`). Nunca concatene valores no SQL: evita
  SQL injection e permite reaproveitar o plano de execução.
- Nomes dinâmicos (coluna de ordenação, tabela) só de uma lista permitida.
- **Chave gerada:** `INSERT ... RETURNING id INTO :id` com
  `{ id: { dir: oracledb.BIND_OUT, type: oracledb.NUMBER } }`, ou
  identity column (`GENERATED ALWAYS AS IDENTITY`, 12c+).
- **Paginação:** `ORDER BY ... OFFSET :off ROWS FETCH NEXT :lim ROWS ONLY`
  (12c+). Sempre com `ORDER BY` estável.
- **Lotes:** `executeMany` para inserir/atualizar muitas linhas de uma vez.
- **Leituras grandes:** `queryStream` ou `resultSet` em vez de carregar tudo.
- **Datas:** `TIMESTAMP WITH TIME ZONE` para instantes; cuidado com a
  sessão (`ALTER SESSION SET TIME_ZONE`).
- **NUMBER:** valores acima de 2^53 viram `string` ou `bigint`; dinheiro como
  `NUMBER(p,s)` no banco e um value object `Money` no domínio (centavos inteiros).
- **CLOB/BLOB:** `fetchInfo` com `type: oracledb.STRING`/`BUFFER` para
  tamanhos moderados; streams para grandes.
- **PL/SQL:** chame procedures com `BEGIN pkg.proc(:a, :b); END;` e binds
  `BIND_OUT`. Mantenha regra de negócio no domínio TypeScript, salvo motivo
  forte (performance, regra já existente no banco).
- **Erros:** mapeie códigos `ORA-` relevantes para erros de domínio na infra
  (ex.: `ORA-00001` unique constraint para `DuplicateEmailError`).

## Modelagem

- Chaves primárias substitutas (identity ou sequence) e chaves naturais com
  `UNIQUE`.
- Constraints no banco (`NOT NULL`, `CHECK`, `FOREIGN KEY`) como segunda
  linha de defesa, além da validação no domínio.
- Índices para colunas de filtro e de junção; confira com `EXPLAIN PLAN`.
- Migrações versionadas (Flyway, Liquibase ou scripts numerados), nunca
  alteração manual em produção.
