---
name: typescript-node
description: Use ao escrever, configurar ou revisar código TypeScript para Node.js ou Bun, incluindo tsconfig estrito, modelagem com tipos, classes e generics, async/await, módulos ESM, validação de entrada, erros, streams e tempo real. Baseado em Guia prático de TypeScript, Canivete suíço do desenvolvedor Node e Aplicações web real time com Node.js.
---

# TypeScript com Node e Bun

TypeScript serve para que o compilador rejeite estados impossíveis antes do código rodar. Esta skill define o padrão do projeto: tipagem estrita, orientação a objetos com interfaces pequenas, assincronia correta e bordas validadas.

## Quando usar

- Criar ou revisar um `tsconfig.json`, `package.json` ou estrutura de projeto.
- Modelar entidades, objetos de valor e contratos com tipos.
- Escrever código assíncrono (I/O, filas, banco Oracle via `node-oracledb`).
- Escolher entre Node e Bun para uma tarefa.

## Configuração base

```jsonc
{
  "compilerOptions": {
    "target": "ES2022", "module": "NodeNext", "moduleResolution": "NodeNext",
    "strict": true, "noUncheckedIndexedAccess": true, "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true, "noFallthroughCasesInSwitch": true,
    "useUnknownInCatchVariables": true, "verbatimModuleSyntax": true,
    "isolatedModules": true, "skipLibCheck": true, "outDir": "dist"
  }
}
```

- `"type": "module"` no `package.json`; use ESM em código novo.
- Bun roda `.ts` direto (`bun run`, `bun test`); no Node, `tsx` em dev e `tsc` no build, ou o suporte nativo a tipos do Node recente apenas para scripts.
- Lint com ESLint + `typescript-eslint` (regras `strict-type-checked`), formatação com Prettier ou Biome.

## Regras de tipagem

1. **Nada de `any`** sem comentário justificando. Para dado desconhecido use `unknown` e estreite.
2. **Valide na borda** (HTTP, fila, arquivo, variáveis de ambiente) com um schema (Zod, Valibot, TypeBox) e derive o tipo dele (`z.infer`). Dentro do domínio, confie nos tipos.
3. **Torne estados impossíveis irrepresentáveis**: uniões discriminadas (`{ status: "pago"; pagoEm: Date } | { status: "aberto" }`) e `switch` exaustivo com `never`.
4. **Tipos de domínio fortes**: brand types ou objetos de valor para `Cpf`, `Email`, `Dinheiro`; não passe `string` e `number` crus entre camadas.
5. **`readonly` por padrão** em propriedades e arrays (`readonly Item[]`).
6. **`interface` para contratos** que classes implementam; `type` para uniões e composições.
7. **Generics com restrição** (`<T extends Entidade>`); se o generic não relaciona dois tipos, não precisa dele.
8. Evite `enum` numérico; prefira união de literais ou objeto `as const`.
9. Sem asserção `as` para silenciar erro; asserções só em testes ou após validação.

## Orientação a objetos

- Classes para entidades e serviços com dependências; construtor recebe interfaces (injeção de dependência), campos `private readonly`.
- Use `#privado` quando o encapsulamento precisar valer em runtime.
- Fábricas estáticas (`Pedido.criar`) que validam invariantes e retornam a instância ou um erro de domínio.
- Herança só para "é um" verdadeiro e rasa; `override` explícito.

## Assincronia

- Sempre `await` ou retorne a promise; ative a regra `no-floating-promises`.
- Paralelize o que é independente: `Promise.all`, ou `Promise.allSettled` quando falhas parciais são aceitáveis.
- Limite a concorrência ao acessar banco ou APIs externas (pool do `oracledb`, `p-limit`).
- Cancelamento e timeout com `AbortController`/`AbortSignal.timeout(ms)` em `fetch` e chamadas longas.
- Nunca bloqueie o event loop com CPU pesada; use `worker_threads` ou mova para um job.
- Streams (`node:stream/promises` `pipeline`) para arquivos e respostas grandes; não carregue tudo em memória.
- Tempo real: WebSocket (`ws`, ou o `Bun.serve` com `websocket`) com heartbeat, reconexão no cliente e salas por tópico; escale horizontalmente com um pub/sub (Redis) entre instâncias.

## Erros

- Lance subclasses de `Error` com `cause` (`new ErroDeDominio("...", { cause })`); o tratador na borda traduz para HTTP.
- Para fluxos esperados (validação, regra de negócio), considere um `Result<T, E>` em vez de exceção.
- Trate `unhandledRejection` e `uncaughtException` registrando e encerrando o processo; o orquestrador reinicia.

## Projeto e operação

- Configuração por variáveis de ambiente validadas na inicialização; falhe rápido se faltar algo.
- Logs estruturados em JSON (pino) com id de correlação.
- Encerramento gracioso: em `SIGTERM`, pare de aceitar requisições, termine as em andamento e feche o pool do Oracle (`await pool.close(10)`).
- `node-oracledb`: use pool, *bind variables* sempre (nunca concatene SQL), `outFormat: OUT_FORMAT_OBJECT`, e mapeie linhas para objetos de domínio no repositório.
- Fixe a versão do runtime (`.nvmrc`/`engines`, `packageManager`) e use o lockfile.

## Saída esperada

Código TypeScript que compila com `strict` sem `any`, com a validação na borda, as dependências injetadas e o tratamento de erros explícito. Ao revisar, aponte cada violação destas regras com a correção.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Guia prático de TypeScript* (Casa do Código). Tipos, interfaces, classes, generics, módulos e configuração do compilador.
- *Canivete suíço do desenvolvedor Node* (Casa do Código). Ecossistema, npm, ferramentas e boas práticas em Node.
- *Aplicações web real time com Node.js* (Casa do Código). Event loop, WebSockets e aplicações em tempo real.
- Para Oracle no Node, não há livro no acervo: use a documentação oficial do `node-oracledb`.

Skills relacionadas: `api-rest`, `design-patterns`, `tdd`, `modelagem-oracle`, `tempo-real`.
