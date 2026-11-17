# TypeScript com Node.js e Bun

## tsconfig mínimo recomendado

```jsonc
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "useUnknownInCatchVariables": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "outDir": "dist"
  }
}
```
No Bun, `"module": "Preserve"` e `"moduleResolution": "Bundler"` também
funcionam; o Bun executa `.ts` direto, mas rode `tsc --noEmit` no CI para
checar tipos (o Bun não checa).

## Estrutura de pastas (camadas)

```
src/
  domain/          entidades, value objects, eventos, portas (interfaces)
  application/     casos de uso (um por classe), DTOs de entrada/saída
  infra/
    oracle/        repositórios, mappers linha <-> domínio, pool
    http/          controllers, rotas, validação de entrada
  main.ts          composition root: cria instâncias e injeta dependências
test/
  unit/            domínio e casos de uso com fakes em memória
  integration/     repositórios contra um Oracle real (container)
```
Regra: `domain` não importa nada de `application` nem `infra`;
`application` importa só `domain`.

## Tipos de domínio

- `readonly` em propriedades e arrays; objetos imutáveis por padrão.
- Value objects com construtor privado e fábrica que valida:

```ts
export class Email {
  private constructor(readonly value: string) {}
  static parse(raw: string): Email {
    const v = raw.trim().toLowerCase();
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v)) throw new InvalidEmailError(raw);
    return new Email(v);
  }
  equals(other: Email) { return this.value === other.value; }
}
```
- IDs tipados (branded types) para não misturar `UserId` com `OrderId`:
  `type UserId = string & { readonly __brand: 'UserId' }`.
- Uniões discriminadas para estados e resultados; `switch` com checagem de
  exaustividade (`const _x: never = state`).

## Erros

```ts
export abstract class DomainError extends Error {
  abstract readonly code: string;
  constructor(message: string) { super(message); this.name = new.target.name; }
}
export class InvalidEmailError extends DomainError { readonly code = 'INVALID_EMAIL'; }
export class OrderNotFoundError extends DomainError { readonly code = 'ORDER_NOT_FOUND'; }
```
A camada HTTP traduz `DomainError` para status (400/404/409); erros
inesperados viram 500 com log, sem vazar detalhes.

## Injeção de dependência

- Pelo construtor, com tipos de interface.
- Sem container mágico no início: uma `main.ts` que monta tudo é o mais claro.
  Adote um container (ex.: tsyringe, inversify) só quando a montagem manual
  doer de verdade.

## Validação na borda

Valide entrada externa (HTTP, fila, arquivo) com um schema (ex.: `zod`) e
converta para tipos de domínio. Dentro do domínio, confie nos tipos.

## Assíncrono

- Sempre `await` ou retorne a promise; nunca deixe promise solta.
- `Promise.all` para tarefas independentes; limite a concorrência em lotes
  grandes (o pool do banco tem tamanho finito).
- Use `AbortSignal` para timeouts em chamadas externas.

## Testes

- Node: `node:test` + `assert` (nativo) ou Vitest. Bun: `bun test`.
- Domínio e casos de uso: testes unitários com repositórios fake em memória.
- Repositórios Oracle: testes de integração contra Oracle Free em container
  (`gvenzl/oracle-free`).
- Nomeie o teste pelo comportamento: `"rejeita pedido sem itens"`.

## Node x Bun

| Tema | Node | Bun |
|---|---|---|
| Executar TS | `tsx`, ou `--experimental-strip-types` nas versões recentes | nativo |
| Test runner | `node:test`, Vitest, Jest | `bun test` |
| Pacotes | npm/pnpm | `bun install` (lê `package.json`) |
| Drivers nativos | suporte completo | maioria funciona; confirme antes (ex.: `oracledb`) |

Prefira APIs padrão (`fetch`, `URL`, `Web Crypto`, `node:` imports) para o
código rodar nos dois.
