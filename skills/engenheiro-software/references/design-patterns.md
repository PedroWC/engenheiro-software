# Design patterns em TypeScript

Catálogo baseado em *Padrões de Projetos* (Gamma, Helm, Johnson, Vlissides, o
"GoF"), mais padrões de aplicação de *Arquitetura Limpa* e de DDD (Evans).
Os exemplos são originais e curtos. Veja [livros.md](livros.md).

Regra de ouro: aplique o padrão quando o problema já existe. Um padrão sem
problema é complexidade acidental.

## Criacionais

### Factory Method / Simple Factory
Quando: a classe concreta depende de configuração ou de dado de entrada.
```ts
interface Notifier { send(to: string, msg: string): Promise<void>; }
class NotifierFactory {
  static create(channel: 'email' | 'sms'): Notifier {
    switch (channel) {
      case 'email': return new EmailNotifier();
      case 'sms': return new SmsNotifier();
    }
  }
}
```

### Builder
Quando: objeto com muitos campos opcionais ou montagem em etapas.
```ts
class QueryBuilder {
  private readonly where: string[] = [];
  private readonly binds: Record<string, unknown> = {};
  filter(col: string, value: unknown): this {
    this.where.push(`${col} = :${col}`); this.binds[col] = value; return this;
  }
  build(table: string) {
    const clause = this.where.length ? ` WHERE ${this.where.join(' AND ')}` : '';
    return { sql: `SELECT * FROM ${table}${clause}`, binds: this.binds };
  }
}
```
(Nomes de coluna/tabela devem vir de uma lista permitida, nunca do usuário.)

### Singleton
Use com muito cuidado: é estado global. Em Node, prefira uma única instância
criada na raiz de composição e injetada (ex.: o pool do Oracle).

## Estruturais

### Adapter
Quando: integrar uma lib ou API externa sem espalhar o formato dela.
```ts
interface PaymentGateway { charge(amount: Money, card: CardToken): Promise<ChargeId>; }
class StripeAdapter implements PaymentGateway {
  constructor(private readonly client: StripeClient) {}
  async charge(amount: Money, card: CardToken) {
    const r = await this.client.charges.create({ amount: amount.cents, source: card.value });
    return ChargeId.of(r.id);
  }
}
```

### Decorator
Quando: adicionar cache, log, retry ou métricas sem mexer na classe original.
```ts
class CachedProductRepository implements ProductRepository {
  constructor(private readonly inner: ProductRepository, private readonly cache: Cache) {}
  async byId(id: ProductId) {
    return (await this.cache.get(id.value)) ?? this.inner.byId(id);
  }
}
```

### Facade
Quando: um caso de uso precisa orquestrar vários subsistemas; o cliente vê uma
interface simples.

### Composite
Quando: estruturas em árvore tratadas de forma uniforme (menu, categorias,
regras compostas).

## Comportamentais

### Strategy
Quando: algoritmo intercambiável (cálculo de frete, desconto, imposto).
```ts
interface DiscountStrategy { apply(total: Money): Money; }
class NoDiscount implements DiscountStrategy { apply(t: Money) { return t; } }
class PercentDiscount implements DiscountStrategy {
  constructor(private readonly pct: number) {}
  apply(t: Money) { return t.multiply(1 - this.pct / 100); }
}
```

### Template Method
Quando: o fluxo é fixo e alguns passos variam. Uso legítimo de herança
(exemplo em [solid-clean-code.md](solid-clean-code.md)).

### Observer / Domain Events
Quando: algo aconteceu e outras partes precisam reagir sem acoplamento.
Em Node, um `EventEmitter` tipado ou um despachante de eventos de domínio.
```ts
type DomainEvent = { type: 'OrderPlaced'; orderId: string } | { type: 'OrderCancelled'; orderId: string };
interface EventBus { publish(e: DomainEvent): Promise<void>; subscribe<T extends DomainEvent['type']>(t: T, h: (e: Extract<DomainEvent, { type: T }>) => Promise<void>): void; }
```

### Command
Quando: encapsular uma operação para fila, auditoria, desfazer ou retry.
Casos de uso no estilo `PlaceOrder.execute(cmd)` são uma forma de Command.

### State
Quando: o objeto muda de regras conforme o estado (pedido: rascunho, pago,
enviado, cancelado). Cada estado é uma classe que decide as transições válidas.

### Chain of Responsibility
Quando: pipeline de validações ou middlewares em que cada elo decide passar
adiante.

## Padrões de aplicação e domínio

| Padrão | Para quê |
|---|---|
| Repository | Coleção de agregados; esconde SQL do domínio. |
| Unit of Work | Agrupa alterações em uma transação. |
| Entity | Objeto com identidade que persiste no tempo. |
| Value Object | Imutável, comparado por valor (`Money`, `Email`, `Cpf`). |
| Aggregate | Fronteira de consistência; acesso só pela raiz. |
| Domain Service | Regra que não pertence a uma entidade só. |
| Ports and Adapters (hexagonal) | Núcleo define portas; infraestrutura fornece adaptadores. |
| DTO / Mapper | Fronteira entre camadas; nunca exponha entidade direto na API. |

## Anti-padrões a apontar em revisão

- **God object:** classe que sabe e faz tudo.
- **Anemic domain model:** entidades só com getters/setters e regras em
  "services" procedurais.
- **Service locator escondido:** `Container.get()` no meio do domínio.
- **Herança para reaproveitar código:** prefira composição.
- **Padrão pelo padrão:** fábrica de fábrica para um único tipo.
