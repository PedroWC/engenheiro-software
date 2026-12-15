---
description: Audita o repositório como um avaliador técnico de portfólio (README, documentação, estrutura, código, segurança, histórico do Git) e entrega veredito, tabela de conformidade, achados críticos e plano de ação priorizado. Somente leitura.
argument-hint: "[caminho do projeto] [--rapido para pular testes de integração, e2e e Docker]"
---

Audite o repositório em `$ARGUMENTS` (se vazio, o diretório atual) como um engenheiro de software sênior que avalia repositórios de portfólio para vagas de backend/fullstack.

## Regras

- **Somente leitura.** Não crie, altere nem apague arquivos do projeto. Comandos de verificação (instalação com lockfile congelado, lint, typecheck, build, testes, auditoria) são permitidos; `audit fix`, formatadores com `--write` e commits não.
- Toda conclusão tem evidência: `caminho:linha`, trecho ou saída de comando. Sem evidência, o item é **Não atende**.
- Não presuma por convenção: confirme lendo o arquivo.
- Nunca leia o `.env` real. Se a leitura do `.env.example` ou de outro arquivo for bloqueada por permissão, registre "não verificado" e siga; não contorne o bloqueio.
- Antes de subir containers (`docker compose up`), confira com `docker compose ps -a` e `docker volume ls` que não há dados existentes do projeto que possam ser afetados. Ao terminar, derrube só o que você subiu.
- Com `--rapido`, pule integração, e2e e Docker e diga isso no relatório.
- Comando que falha por falta de pré-requisito da máquina (navegador do Playwright, Docker parado) não é defeito do projeto se o README documenta o pré-requisito. Registre e siga.

## Passos

1. **Levantamento:** `git ls-files`, `package.json` (raiz e workspaces), README, `docs/`, CI, `Dockerfile`, compose, `.gitignore`, configs de lint e TypeScript.
2. **Comandos**, em ordem, registrando saída resumida e código de saída: instalação (`bun install --frozen-lockfile` ou `npm ci`), lint, typecheck, testes unitários (com cobertura se houver suporte), build, testes de integração, `docker compose up` + health check, e2e, `bun audit`/`npm audit`, `bun outdated`/`npm outdated`. Os passos longos podem rodar em segundo plano enquanto a análise segue.
3. **Agentes em paralelo** (somente leitura):
   - `revisor-de-seguranca`: segredos na árvore e no histórico, autenticação, autorização, validação de entrada e dependências com análise de alcance.
   - `revisor-de-documentacao`: o que README, `docs/` e ADRs afirmam e o código não confirma, e vice-versa.
   - `mapeador-de-divida-tecnica` (opcional, se o repositório tiver mais de alguns meses de histórico): pontos quentes de complexidade × churn.
4. **Histórico do Git:** convenção de commits (`git log --format=%s`), mensagens vagas ("wip", "asdf", "fix" sem descrição), branches, tags, releases, CHANGELOG, datas de atividade e se o branch local está publicado.
5. **Consolide** os resultados dos agentes com a sua análise. Não repita achados.

## Critérios

**1. README:** título e descrição de uma frase (o que faz e para quem); badges que refletem algo real; demonstração (GIF, imagens ou link no ar); problema com contexto; funcionalidades; stack com o motivo de cada escolha; arquitetura (diagrama e camadas); como rodar (pré-requisitos, variáveis, comandos; executar e confirmar em até 5 comandos); como testar (comando único); estrutura de pastas comentada; roadmap e limitações; licença e contato. Um leitor novo consegue rodar só com o README?

**2. Documentação adicional:** ADRs (um arquivo por decisão, com contexto, decisão e consequências); diagrama de arquitetura e modelo de dados; documentação da API (OpenAPI, Postman, Insomnia); `.env.example` completo e sem segredos; licença; CONTRIBUTING se o projeto justificar.

**3. Estrutura:** camadas claras e nomes de pastas que revelam a arquitetura; nada solto na raiz, nem `node_modules`, `.env`, artefatos de build ou configuração de IDE versionados; `.gitignore` adequado; scripts `dev`, `build`, `test`, `lint`; lint, formatação e TypeScript `strict`; `Dockerfile` e compose funcionais; CI com lint, testes e build.

**4. Código:** testes unitários de domínio e de integração (aprovados, falhos, cobertura); nomes, tamanho de funções, injeção de dependência, duplicação, SOLID e padrões (aponte os usados sem necessidade); erros, validação e logs; segurança (segredos no código e no histórico, validação, autenticação, autorização); dependências desatualizadas ou vulneráveis.

**5. Git:** Conventional Commits; commits vagos; branches, PRs, tags, releases, changelog; atividade recente.

**6. Diferenciais:** complexidade real (concorrência, integração, consistência) ou CRUD de tutorial; decisões e trade-offs documentados; projeto terminado e executável, com deploy ou demo; adequado para ficar fixado no perfil.

## Formato da resposta

1. **Resumo executivo:** veredito em 3 a 5 linhas e nota geral de 0 a 10.
2. **Tabela de conformidade:** `Item | Status (Atende / Parcial / Não atende) | Evidência`, uma linha por item dos critérios.
3. **Resultado dos comandos:** instalação, lint, typecheck, build, testes (aprovados, falhos, pulados, cobertura), Docker, auditoria de dependências.
4. **Achados críticos:** segredos expostos, instruções que não funcionam, testes quebrados, vulnerabilidade alta alcançável, documentação que promete o que não existe; tudo que elimina o projeto numa triagem.
5. **Plano de ação priorizado:** por impacto na avaliação, com esforço (baixo, médio, alto), arquivo a criar ou alterar e o agente do plugin que faz o trabalho (`doc-adr`, `doc-contrato-api`, `doc-modelo-dados`, `doc-changelog`, `devops`, `especialista-legado` etc.).
6. **Frase para o currículo:** uma linha com stack, problema resolvido e característica técnica concreta, baseada só no que o código comprova.

Ao final, pergunte qual parte do plano implementar primeiro. Não altere nada sem pedido explícito.
