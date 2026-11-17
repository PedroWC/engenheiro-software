# engenheiro-software

Plugin do Claude Code que faz o Claude trabalhar como engenheiro de software
sênior em qualquer repositório: segue regras de engenharia (SOLID, clean code,
arquitetura limpa, TDD, segurança, entrega contínua), usa skills por área e
delega trabalho a agentes especialistas, de documentação e de testes.

Stack padrão: TypeScript estrito com Node.js ou Bun, e Oracle. As regras e o
`CLAUDE.md` do próprio projeto têm precedência sobre as do plugin.

## Instalação

No Claude Code:

```
/plugin marketplace add PedroWC/engenheiro-software
/plugin install engenheiro-software@engenheiro-software
```

Para o time inteiro usar o plugin num repositório, adicione ao
`.claude/settings.json` do projeto:

```json
{
  "extraKnownMarketplaces": {
    "engenheiro-software": {
      "source": { "source": "github", "repo": "PedroWC/engenheiro-software" }
    }
  },
  "enabledPlugins": { "engenheiro-software@engenheiro-software": true }
}
```

Para testar localmente a partir de um clone: `claude --plugin-dir /caminho/do/clone`.

## Como as regras chegam ao projeto

O hook `SessionStart` (`hooks/hooks.json`) injeta o conteúdo de
[`regras/regras.md`](regras/regras.md) no contexto ao iniciar, retomar, limpar
ou compactar a sessão. Não precisa copiar nada para o repositório. São 41 regras
curtas, agrupadas por tema (código, TypeScript, arquitetura, Oracle, testes,
desempenho, entrega, segurança, APIs, produto e time), cada uma com o livro de
origem.

Para desligar as regras e manter o resto, desabilite o plugin naquele projeto
ou sobrescreva a regra no `CLAUDE.md` do projeto, que tem precedência.

## Estrutura

```
.claude-plugin/plugin.json      manifesto
.claude-plugin/marketplace.json marketplace (este repositório)
regras/regras.md                regras injetadas pelo hook
hooks/hooks.json                hook SessionStart
skills/<nome>/SKILL.md          40 skills
agents/<nome>.md                44 agentes
commands/<nome>.md              /documentar, /testar, /ui-ux
```

## Comandos

| Comando | O que faz |
|---|---|
| `/documentar [alvo ou lista]` | O `doc-seletor` propõe quais documentos escrever. Depois da sua aprovação, cada um é delegado ao agente `doc-*`. Aceita lista direta: `/documentar readme, adr, openapi`. |
| `/testar [alvo ou lista]` | O `teste-seletor` propõe os tipos de teste e os pré-requisitos. Depois da aprovação, delega a cada `teste-*` e roda a suíte depois de cada um. Aceita lista direta: `/testar unitario src/dominio`. |
| `/ui-ux [criar\|revisar\|acessibilidade\|design-system\|pesquisar] <alvo>` | Fluxo de UI/UX. No modo `criar`: proto-persona → tokens → designer (com aprovação da direção) → revisão heurística e de acessibilidade → plano de teste com usuários. |

## Skills

**Principal:** `engenheiro-software`: SOLID, clean code, OOP, design patterns,
TypeScript com Node/Bun e Oracle, com checklist de revisão e referências em
`references/`.

| Área | Skills |
|---|---|
| Qualidade e arquitetura | `revisao-de-codigo`, `refatoracao`, `arquitetura-ddd`, `tdd`, `bdd`, `design-patterns`, `codigo-legado`, `dsl` |
| Linguagem e dados | `typescript-node`, `modelagem-oracle`, `nosql`, `algoritmos-e-complexidade`, `regex`, `dados-e-estatistica` |
| APIs e redes | `api-rest`, `redes-e-http` |
| Entrega e infra | `git-fluxo`, `ci-cd`, `containers`, `linux-servidor`, `aws-arquitetura`, `aws-seguranca`, `azure` |
| Front-end e UI | `arquitetura-css`, `layout-e-grid`, `tipografia-e-cor`, `design-responsivo`, `componentes-de-interface`, `design-system-tokens`, `microinteracoes-e-animacao`, `pwa-e-performance-percebida`, `acessibilidade-web`, `seo`, `mobile-android` |
| UX | `heuristicas-de-usabilidade`, `pesquisa-com-usuario`, `wireframe-e-prototipo`, `formularios-e-microtextos` |
| Planejamento | `estimativa-e-planejamento` |

As skills são acionadas pela descrição. Não é preciso chamá-las pelo nome.

## Agentes

Peça por nome ("use o agente arquiteto para propor a estrutura do módulo de
faturamento") ou use os comandos acima.

### Especialistas

| Agente | Papel | Edita arquivos? |
|---|---|---|
| `arquiteto` | Estrutura, camadas, limites e contratos com trade-offs antes do código | Não |
| `especialista-legado` | Mapeia, cria costuras, escreve testes de caracterização e só então muda o código | Sim |
| `devops` | Dockerfile, compose, CI/CD, Kubernetes, deploy com rollback | Sim (sem deploy real) |
| `arquiteto-aws` | Infra AWS pelos pilares Well-Architected, com custo e DR | Não |
| `revisor-de-seguranca` | Autenticação, autorização (IDOR), injeção, segredos, IAM, LGPD | Não |
| `otimizador-de-performance` | Mede, acha o gargalo, corrige e mede de novo | Sim |
| `designer-de-api` | Contrato OpenAPI 3.1 antes da implementação; revisa breaking changes | Só o contrato |
| `revisor-ux` | Heurísticas de Nielsen, WCAG 2.2 AA, responsividade e texto | Não |
| `planejador-agil` | Histórias INVEST, estimativa, previsão de release, retrospectivas | Só docs |
| `analista-de-produto` | Problema, hipóteses, experimento mais barato, MVP e métricas | Só docs |
| `entrevistador-tecnico` | Simula entrevistas técnicas e avalia | Arquivos temporários |
| `mentor-de-carreira` | Plano de estudos, crescimento de nível, empregabilidade | Não |
| `lider-tecnico` | Feedback, 1:1, delegação, conflitos, dívida técnica com o negócio | Não |

### UI/UX

| Agente | Papel |
|---|---|
| `designer-de-interface` | Direção de design para aprovar, depois implementa em HTML/CSS ou React/TSX com todos os estados |
| `pesquisador-ux` | Plano de pesquisa, roteiros, teste de usabilidade, personas e jornada em `docs/ux/` |
| `revisor-acessibilidade` | Auditoria WCAG 2.2 AA por critério, contraste calculado, correções sugeridas (somente leitura) |
| `curador-design-system` | Inventário de valores literais, proposta de tokens, migração em lotes |

### Documentação

| Agente | Gera |
|---|---|
| `doc-seletor` | Plano de quais documentos escrever (somente leitura) |
| `doc-visao-produto` | `docs/produto/visao.md` |
| `doc-requisitos` | `docs/requisitos/ers.md` |
| `doc-historias-casos-uso` | `docs/requisitos/historias.md` ou `casos-de-uso.md` |
| `doc-regras-negocio-glossario` | `docs/dominio/regras-e-glossario.md` |
| `doc-arquitetura-c4` | `docs/arquitetura/c4.md` |
| `doc-adr` | `docs/adr/NNNN-*.md` |
| `doc-modelo-dados` | `docs/dados/modelo.md` |
| `doc-contrato-api` | `docs/api/openapi.yaml` |
| `doc-readme` | `README.md` |
| `doc-contributing` | `CONTRIBUTING.md` |
| `doc-changelog` | `CHANGELOG.md` |
| `doc-plano-testes` | `docs/qualidade/plano-de-testes.md` |
| `doc-deploy-runbook` | `docs/operacao/deploy-e-runbook.md` |
| `doc-seguranca` | `docs/seguranca/seguranca.md` |

### Testes

| Agente | Papel | Ferramenta preferida |
|---|---|---|
| `teste-seletor` | Plano de tipos de teste, alvos e pré-requisitos (somente leitura) | — |
| `teste-unitario` | Entidades, objetos de valor, casos de uso | `bun test`, `node:test`, Vitest, Jest |
| `teste-integracao` | Repositórios, SQL, transações, rotas HTTP | Testcontainers + `gvenzl/oracle-free` |
| `teste-plsql` | Packages, procedures, functions e triggers | utPLSQL |
| `teste-contrato` | API contra o OpenAPI ou contratos de consumidor | Ajv, Pact |
| `teste-aceitacao-bdd` | Exemplos de negócio em Dado/Quando/Então | `@cucumber/cucumber` |
| `teste-e2e` | Poucos fluxos críticos, com Page Objects | Playwright |
| `teste-propriedades` | Invariantes de funções puras | fast-check |
| `teste-caracterizacao` | Rede de proteção para código legado | Snapshots / golden master |
| `teste-desempenho` | Carga, estresse, microbenchmarks, planos de execução | k6, autocannon, mitata |
| `teste-seguranca` | AuthN/AuthZ, injeção, LGPD, cabeçalhos, dependências | `npm audit`, ZAP baseline |
| `teste-mutacao` | Mede a eficácia da suíte e mata mutantes sobreviventes | StrykerJS |

Todos os agentes seguem o mesmo bloco de regras: investigar antes de opinar,
citar evidência `arquivo:linha`, não inventar (marcam `[A CONFIRMAR]`),
apresentar trade-offs e ficar no próprio papel, sem commit, push, deploy ou
instalação sem pedido.

### Modelo sugerido

Os agentes usam `model: inherit`. Use Opus com esforço alto em `arquiteto`,
`arquiteto-aws`, `revisor-de-seguranca`, `especialista-legado`,
`otimizador-de-performance`, `doc-seletor`, `doc-requisitos`,
`doc-arquitetura-c4`, `doc-seguranca`, `teste-seletor`, `teste-integracao`,
`teste-caracterizacao`, `teste-seguranca` e `teste-mutacao`. Para os demais,
Sonnet com esforço médio é suficiente.

## Direitos autorais

O plugin não copia trechos de livros. Ele resume ideias com palavras próprias e
indica título, autor e capítulo ou tema para quem quiser ler a obra original.

## Licença

MIT.
