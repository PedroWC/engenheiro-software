---
name: ci-cd
description: Use ao criar ou revisar um pipeline de integração e entrega contínua (GitHub Actions, GitLab CI, Jenkins), ao definir estágios de commit, testes e deploy, ao planejar estratégias de release (blue-green, canário, feature flags) ou ao migrar banco de dados junto com o deploy. Baseado em Humble e Farley (Entrega Contínua), DevOps na Prática e Jenkins.
---

# CI/CD: integração e entrega contínua

Entregar uma nova versão deve ser um evento rotineiro, rápido e repetível, não um fim de semana de trabalho. A ideia central de Humble e Farley é o **pipeline de implantação**: todo commit passa pelos mesmos estágios automatizados, e cada estágio aumenta a confiança de que aquela versão pode ir para produção. Esta skill resume os princípios; para os detalhes, leia os capítulos indicados em Fontes.

## Quando usar

- Projeto novo: montar o pipeline no primeiro dia, antes da primeira funcionalidade.
- Pipeline lento, instável ("flaky") ou que só uma pessoa sabe operar.
- Deploy manual, com passos em wiki ou acesso direto ao servidor.
- Planejar release com risco: migração de banco, mudança de contrato de API, troca de infraestrutura.

## Princípios (Entrega Contínua, cap. 1 e 5)

1. **Tudo em controle de versão**: código, testes, scripts de build e deploy, configuração de ambiente, migrações de banco. Se não está no repositório, não existe (cap. 2).
2. **Gere o artefato uma única vez** e promova o mesmo binário ou imagem por todos os ambientes. Recompilar por ambiente invalida os testes anteriores.
3. **O mesmo processo de deploy em todos os ambientes**, mudando só a configuração (cap. 6).
4. **Se dói, faça com mais frequência**: integração, deploy e migração de dados deixam de doer quando viram rotina.
5. **Pipeline vermelho é prioridade do time**: ninguém faz commit em cima de build quebrado (cap. 3).
6. **Pronto significa em produção** (ou pronto para ir), não "funciona na minha máquina".

## Estágios do pipeline

| Estágio | O que roda | Meta de tempo | Livro |
|---|---|---|---|
| Commit | compilação/`tsc --noEmit`, lint, testes unitários, análise estática, empacotamento | menos de 10 min | Entrega Contínua, cap. 7 |
| Aceitação | testes de aceitação contra o artefato implantado num ambiente igual ao de produção | dezenas de minutos | cap. 8 |
| Não funcionais | capacidade, segurança, desempenho, em paralelo quando possível | conforme o risco | cap. 9 |
| Homologação / exploratório | testes manuais e demonstração, sobre o mesmo artefato | sob demanda | cap. 10 |
| Produção | deploy automatizado com um botão (ou automático), com rollback | minutos | cap. 10 |

Regra prática para TypeScript com Node ou Bun: o estágio de commit roda `bun install --frozen-lockfile` (ou `npm ci`), `tsc --noEmit`, o linter e `bun test`/`vitest run`. Use cache de dependências e paralelize jobs independentes.

## Exemplo mínimo (GitHub Actions)

```yaml
name: pipeline
on: [push, pull_request]
jobs:
  commit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v2
      - run: bun install --frozen-lockfile
      - run: bunx tsc --noEmit
      - run: bun run lint
      - run: bun test --coverage
  seguranca:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0          # histórico inteiro para a busca de segredos
      - uses: oven-sh/setup-bun@v2
      - run: bun install --frozen-lockfile
      - run: bun audit --audit-level=high   # ou npm audit --omit=dev --audit-level=high
      - uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
  imagem:
    needs: [commit, seguranca]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t registro/app:${{ github.sha }} .
      # publique com a tag do commit; o mesmo artefato vai para homologação e produção
```

No Jenkins, o equivalente é um `Jenkinsfile` declarativo versionado junto do código (Jenkins, cap. 5), com estágios de build, publicação do pacote no repositório de artefatos (cap. 4), migração de banco (cap. 7) e promoção (cap. 9).

## Estratégias de release (Entrega Contínua, cap. 10; DevOps na Prática, cap. 8)

- **Blue-green**: dois ambientes idênticos; o roteador troca de um para o outro. Rollback é trocar de volta.
- **Canário**: uma fração pequena do tráfego recebe a versão nova; acompanhe as métricas antes de ampliar.
- **Feature flags / feature toggles**: separe *deploy* de *release*. O código vai desligado para produção e é ligado por configuração. Remova a flag quando a funcionalidade estabilizar, senão ela vira dívida.
- **Branch by abstraction** em vez de branches longos (cap. 14): trunk-based development com commits pequenos e integração diária.

## Banco de dados no pipeline (Entrega Contínua, cap. 12; Jenkins, cap. 7)

- Migrações versionadas e automatizadas (Flyway, Liquibase ou o migrador do ORM), aplicadas pelo pipeline, nunca à mão.
- Mudanças em **expandir e contrair**: primeiro adicione a coluna ou tabela nova e escreva nas duas; depois de todos os clientes migrados, remova a antiga. Assim a versão anterior da aplicação continua funcionando e o rollback é possível.
- No Oracle, separe DDL de DML, evite DDL que trava tabela grande no horário de pico e teste a migração contra uma cópia com volume real (veja a skill `modelagem-oracle`).

## Infraestrutura como código e monitoramento (DevOps na Prática, cap. 3, 4 e 6)

- Servidores e ambientes descritos em código (Terraform, Ansible, Puppet, CloudFormation, Bicep). Nada é configurado à mão no servidor; mudança manual é *drift*.
- O pipeline também testa a infraestrutura (plano do Terraform no PR, lint de Dockerfile e YAML).
- Monitore desde o início: saúde, latência, taxa de erro e métricas de negócio. Sem monitoramento, um deploy contínuo é um risco contínuo.

## Métricas do pipeline

- Frequência de deploy, lead time do commit até produção, taxa de falha de mudanças e tempo de recuperação.
- Tempo do estágio de commit. Se passar de 10 minutos, divida, paralelize ou mova testes lentos para o estágio de aceitação.
- Testes instáveis: coloque em quarentena com dono e prazo; não os ignore em silêncio.

## Checklist de revisão de pipeline

- [ ] Pipeline versionado no repositório e executado em todo push e PR
- [ ] Build reproduzível: lockfile, versão fixa de runtime (Node/Bun) e de imagem base
- [ ] Artefato gerado uma vez, identificado pelo commit, promovido entre ambientes
- [ ] Estágio de commit abaixo de 10 minutos
- [ ] Segredos vindos do cofre do provedor de CI, nunca do repositório nem do log
- [ ] Auditoria de dependências com corte (`--audit-level=high`) e varredura de segredos no histórico (gitleaks) em todo PR
- [ ] Mudanças entram por PR com a CI verde; releases marcadas com tag e CHANGELOG
- [ ] Migrações de banco automatizadas e compatíveis com a versão anterior
- [ ] Deploy e rollback com um comando, testados de verdade
- [ ] Estratégia de release definida (blue-green, canário ou flag) para mudanças de risco
- [ ] Alertas e painéis de produção antes da primeira entrega

## Fontes

Resumos e paráfrases; consulte os livros para os exemplos completos. As obras têm direitos autorais e não devem ser copiadas.

- Jez Humble e David Farley, *Entrega Contínua* (Bookman). Cap. 1 (o problema de entregar software), 2 (gerência de configuração), 3 (integração contínua), 4 (estratégia de testes), 5 (anatomia do pipeline), 6 (scripts de build e deploy), 7 (estágio de commit), 8 (testes de aceitação), 9 (requisitos não funcionais), 10 (implantação e entrega de versões), 11 (infraestrutura e ambientes), 12 (dados), 14 (controle de versão avançado).
- *DevOps na Prática: Entrega de Software Confiável e Automatizada* (Casa do Código). Cap. 2 (tudo começa em produção), 3 (monitoramento), 4 e 5 (infraestrutura como código com Puppet), 6 (integração contínua), 7 (pipeline de entrega), 8 (tópicos avançados).
- *Jenkins: Automatize Tudo sem Complicações* (Casa do Código). Cap. 4 (Artifactory), 5 (pipeline de entregas), 6 (segurança), 7 (banco de dados), 9 (promoção), 10 (testes).

Skills relacionadas: `containers`, `linux-servidor`, `aws-arquitetura`, `tdd`, `modelagem-oracle`, `mobile-android`.
