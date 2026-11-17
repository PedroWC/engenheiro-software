# SOLID, clean code e OOP em TypeScript

Resumos com palavras próprias. Fontes: *Arquitetura Limpa* e *Código Limpo*
(Robert C. Martin), *Princípios de Design e Padrões de Projeto* (Robert C. Martin),
*Refatoração* (Martin Fowler). Veja [livros.md](livros.md).

## S - Responsabilidade única (SRP)

Um módulo deve responder a um único ator. Sinal de violação: a mesma classe
muda por pedidos do financeiro *e* do time de relatórios.

```ts
// Ruim: regra de negócio, persistência e formatação juntas
class Invoice {
  calculateTotal(): number { /* ... */ }
  saveToOracle(): Promise<void> { /* ... */ }
  toPdf(): Buffer { /* ... */ }
}

// Melhor: cada motivo de mudança em um lugar
class Invoice {
  constructor(private readonly items: readonly InvoiceItem[]) {}
  total(): Money { return this.items.reduce((s, i) => s.add(i.subtotal()), Money.zero()); }
}
interface InvoiceRepository { save(invoice: Invoice): Promise<void>; }
class InvoicePdfRenderer { render(invoice: Invoice): Buffer { /* ... */ } }
```

## O - Aberto/fechado (OCP)

Novos comportamentos entram como novas classes, sem editar um `switch` central.

```ts
interface ShippingPolicy { cost(order: Order): Money; }

class StandardShipping implements ShippingPolicy { cost(o: Order) { /* ... */ } }
class ExpressShipping implements ShippingPolicy { cost(o: Order) { /* ... */ } }
// Nova modalidade = nova classe; o checkout não muda.
```

## L - Substituição de Liskov (LSP)

Quem usa o tipo base não pode ter surpresas com um subtipo: mesmas
pré-condições (ou mais fracas), mesmas pós-condições (ou mais fortes), sem
exceções novas. O exemplo clássico é `Square extends Rectangle`: mudar a largura
de um quadrado muda a altura, o que quebra quem espera um retângulo.

Sinais: subclasse que lança `NotSupportedError`, método sobrescrito vazio,
`instanceof` espalhado para tratar casos especiais.

## I - Segregação de interfaces (ISP)

```ts
// Ruim: quem só lê é obrigado a depender de escrita
interface UserStore { find(id: UserId): Promise<User | null>; save(u: User): Promise<void>; delete(id: UserId): Promise<void>; }

// Melhor
interface UserReader { find(id: UserId): Promise<User | null>; }
interface UserWriter { save(u: User): Promise<void>; delete(id: UserId): Promise<void>; }
```

## D - Inversão de dependência (DIP)

O caso de uso define a porta; a infraestrutura implementa.

```ts
// domain/ports/OrderRepository.ts
export interface OrderRepository { byId(id: OrderId): Promise<Order | null>; save(o: Order): Promise<void>; }

// application/PlaceOrder.ts
export class PlaceOrder {
  constructor(private readonly orders: OrderRepository, private readonly clock: Clock) {}
  async execute(cmd: PlaceOrderCommand): Promise<OrderId> { /* ... */ }
}

// infra/oracle/OracleOrderRepository.ts implementa OrderRepository
// main.ts (composition root) liga tudo:
const placeOrder = new PlaceOrder(new OracleOrderRepository(pool), new SystemClock());
```

## Clean code: regras práticas

| Tema | Regra |
|---|---|
| Nomes | Pronunciáveis, buscáveis, do domínio. Classe = substantivo, método = verbo. |
| Funções | Pequenas, uma coisa só, um nível de abstração. Evite flags booleanas como argumento: crie duas funções. |
| Argumentos | Zero a dois é ideal; três ou mais vira objeto (`Introduce Parameter Object`). |
| Efeitos | Separe comando (muda estado) de consulta (devolve valor). |
| Erros | Exceções tipadas; não devolva `null` para indicar erro; não engula exceção. |
| Comentários | Explique intenção e decisões; apague comentário que repete o código. |
| Formatação | Conceitos relacionados ficam perto; o arquivo lê de cima para baixo como uma matéria de jornal. |
| Objetos x estruturas | Objetos escondem dados e expõem comportamento; DTOs expõem dados e não têm comportamento. Não misture. |
| Lei de Demeter | Fale só com vizinhos próximos: evite `a.getB().getC().doX()`. |

## Herança bem usada

Use herança quando:
- a relação "é um" é verdadeira e estável no domínio;
- a classe base é abstrata, pequena, e define um esqueleto (Template Method);
- todos os subtipos honram Liskov.

```ts
abstract class ReportGenerator<TRow> {
  // Template method: o fluxo é fixo, os passos variam
  async generate(filter: ReportFilter): Promise<Buffer> {
    const rows = await this.fetch(filter);
    return this.render(this.transform(rows));
  }
  protected abstract fetch(filter: ReportFilter): Promise<TRow[]>;
  protected transform(rows: TRow[]): TRow[] { return rows; } // gancho opcional
  protected abstract render(rows: TRow[]): Buffer;
}

class SalesReport extends ReportGenerator<SaleRow> { /* ... */ }
```

Prefira composição quando o comportamento varia em mais de um eixo, quando a
variação muda em tempo de execução, ou quando a hierarquia passaria de dois
ou três níveis.

## Code smells mais comuns (Fowler)

| Smell | Refatoração típica |
|---|---|
| Método longo | Extrair método |
| Classe grande | Extrair classe |
| Lista longa de parâmetros | Introduzir objeto parâmetro |
| Obsessão por primitivos | Substituir primitivo por value object (`Email`, `Cpf`, `Money`) |
| Switch/if por tipo repetido | Substituir condicional por polimorfismo |
| Inveja de recursos | Mover método para a classe dos dados |
| Cirurgia de espingarda | Mover método/campo para juntar a mudança em um lugar |
| Código duplicado | Extrair método/função, subir método na hierarquia |
