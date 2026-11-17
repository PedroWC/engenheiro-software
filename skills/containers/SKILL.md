---
name: containers
description: Use ao escrever ou revisar um Dockerfile, um docker-compose ou manifestos Kubernetes (Deployment, Service, Ingress, ConfigMap, Secret, HPA, CronJob), ao reduzir o tamanho de imagens ou ao preparar uma aplicação Node/Bun para rodar em contêiner. Baseado em Containers com Docker, Kubernetes e Caixa de Ferramentas DevOps (Casa do Código).
---

# Containers: Docker e Kubernetes

Um contêiner empacota a aplicação com o que ela precisa para rodar, de forma igual no notebook, no CI e em produção. O Kubernetes orquestra esses contêineres: decide onde rodam, reinicia os que caem, escala e expõe na rede. Esta skill resume as práticas dos livros e acrescenta as convenções atuais para Node e Bun.

## Quando usar

- Colocar uma aplicação em contêiner pela primeira vez.
- Imagem grande, build lento ou que muda a cada commit sem motivo.
- Montar ambiente local com banco e dependências (`docker compose`).
- Escrever ou revisar manifestos Kubernetes.

## Dockerfile: regras

1. **Imagem base pequena e com versão fixa**: `node:22-slim`, `oven/bun:1.1-slim` ou distroless. Nunca `latest`.
2. **Multi-stage build**: um estágio compila (com devDependencies), outro roda só com o resultado e as dependências de produção.
3. **Ordem que favorece cache**: copie `package.json` e lockfile, instale, e só depois copie o código (Containers com Docker, cap. 3).
4. **Usuário sem privilégio**: `USER node` (ou outro não root).
5. **Um processo por contêiner**, em primeiro plano, que trata `SIGTERM` para desligar com elegância.
6. **Sem segredo na imagem**: nada de `.env` copiado, nem `ARG` com senha. Segredos entram em tempo de execução.
7. **`.dockerignore`** com `node_modules`, `.git`, `dist`, `coverage`, `.env*`.
8. **Configuração por variáveis de ambiente**, para que a mesma imagem sirva a todos os ambientes (veja a skill `ci-cd`).

```dockerfile
# estágio de build
FROM oven/bun:1.1-slim AS build
WORKDIR /app
COPY package.json bun.lockb ./
RUN bun install --frozen-lockfile
COPY tsconfig.json ./
COPY src ./src
RUN bun build ./src/main.ts --target=bun --outdir=dist

# estágio de execução
FROM oven/bun:1.1-slim
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/dist ./dist
USER bun
EXPOSE 3000
HEALTHCHECK CMD ["bun", "-e", "fetch('http://localhost:3000/health').then(r=>process.exit(r.ok?0:1))"]
CMD ["bun", "dist/main.js"]
```

Com `node-oracledb` em modo thick, a imagem precisa do Oracle Instant Client; prefira o modo thin (padrão desde a versão 6), que dispensa bibliotecas nativas.

## Volumes e rede (Containers com Docker, cap. 4 e 5)

- O contêiner é descartável; dados que precisam sobreviver ficam em volume, nunca na camada gravável.
- Em `compose`, os serviços se enxergam pelo nome na rede interna; exponha para o host só o que precisa.
- Ambiente local com Oracle: `gvenzl/oracle-free` com volume nomeado e `healthcheck` antes de subir a aplicação (`depends_on: condition: service_healthy`).

## Kubernetes: objetos essenciais (Kubernetes, cap. 6 a 16)

| Objeto | Para quê | Capítulo |
|---|---|---|
| Pod | menor unidade; um ou mais contêineres juntos | 6 |
| Service | endereço estável e balanceamento para pods | 7 |
| Ingress | roteamento HTTP por host e caminho | 8 |
| Volume / PersistentVolumeClaim | dados que sobrevivem ao pod | 9 e 10 |
| Secret | dados sensíveis (cifre em repouso e restrinja acesso) | 11 |
| ConfigMap | configuração não sensível | 12 |
| Deployment | réplicas, atualização gradual e rollback | 13 |
| HorizontalPodAutoscaler | escala por CPU, memória ou métrica customizada | 14 |
| CronJob | tarefas agendadas | 15 |
| Namespace | separar times e ambientes | 16 |

Regras para todo Deployment:
- `resources.requests` e `limits` definidos; sem eles o escalonador decide às cegas.
- `readinessProbe` (pronto para receber tráfego) e `livenessProbe` (precisa reiniciar) separadas; a de liveness não deve depender do banco.
- `strategy: RollingUpdate` com `maxUnavailable` coerente e `terminationGracePeriodSeconds` maior que o tempo de drenar as requisições.
- Imagem com tag imutável (o SHA do commit), nunca `latest`.
- `securityContext`: `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, sem `privileged`.
- Manifestos versionados e aplicados pelo pipeline (Helm, Kustomize ou GitOps), nunca `kubectl edit` em produção.

## Antes de escolher Kubernetes

Kubernetes resolve problemas de muitos serviços e times. Para uma ou duas aplicações, um serviço gerenciado (ECS/Fargate, Azure Container Apps, Cloud Run) ou até uma VM com `compose` costuma bastar. A Caixa de Ferramentas DevOps mostra o caminho incremental: primeiro automatizar a máquina (Vagrant e Ansible, cap. 2 e 3), depois contêineres (cap. 9), depois produção (cap. 10).

## Checklist

- [ ] Imagem base com versão fixa, multi-stage e usuário não root
- [ ] `.dockerignore` presente; nenhum segredo nem `.env` na imagem
- [ ] Ordem das camadas aproveita cache das dependências
- [ ] Aplicação trata `SIGTERM` e expõe `/health`
- [ ] Dados persistentes em volume; contêiner descartável
- [ ] Deployment com requests/limits, probes separadas e tag imutável
- [ ] Secrets fora do repositório (Sealed Secrets, External Secrets ou cofre da nuvem)
- [ ] Imagem varrida por vulnerabilidades no pipeline (Trivy, Grype ou o scanner do registro)

## Fontes

Resumos e paráfrases; consulte os livros para os exemplos completos. As obras têm direitos autorais e não devem ser copiadas.

- *Containers com Docker: Do desenvolvimento à produção* (Casa do Código). Cap. 2 (explorando o Docker), 3 (primeira imagem), 4 (volumes), 5 (rede), 6 (Docker Hub), 7 e 8 (trabalhando com Docker).
- *Kubernetes: Tudo sobre orquestração de contêineres* (Casa do Código). Cap. 6 a 16 (pods, services, ingresses, volumes, secrets, ConfigMaps, deployments, HPA, cronjobs, namespaces), 17 (dicas gerais), 18 (referência do kubectl).
- *Caixa de Ferramentas DevOps* (Casa do Código). Cap. 2 (Vagrant), 3 (Ansible), 5 (proxy reverso), 7 (métricas e monitoração), 9 (Docker), 10 (em produção).

Documentação oficial: https://docs.docker.com/ e https://kubernetes.io/docs/ (confira a versão do cluster).

Skills relacionadas: `ci-cd`, `linux-servidor`, `aws-arquitetura`, `azure`.
