---
name: aws-arquitetura
description: Use ao desenhar ou revisar uma arquitetura na AWS (escolha entre EC2, ECS/Fargate, Lambda, RDS, DynamoDB, S3, filas), ao avaliar alta disponibilidade, recuperação de desastres, escalabilidade ou custo, ou ao aplicar o AWS Well-Architected Framework. Baseado nos guias de certificação AWS (Solutions Architect Associate e Professional, DevOps, SysOps), AWS for Beginners e Amazon AWS (Casa do Código).
---

# Arquitetura na AWS

Uma boa arquitetura na nuvem é a que atende aos requisitos de disponibilidade, desempenho e segurança com o menor custo e a menor operação possíveis. O AWS Well-Architected Framework organiza essa avaliação em seis pilares. Esta skill resume os pilares, as decisões de serviço mais comuns e os padrões de disponibilidade e recuperação dos guias de estudo. Para segurança e IAM em detalhe, use a skill `aws-seguranca`.

## Quando usar

- Projeto novo na AWS: escolher computação, banco, armazenamento e rede.
- Revisão de arquitetura existente (custo alto, quedas, gargalo).
- Definir RTO/RPO e estratégia de recuperação de desastres.
- Migração de on-premises (incluindo Oracle) para a AWS.

## Os seis pilares (Solutions Architect Associate, "AWS Well-Architected Framework Pillars")

| Pilar | Pergunta-chave | Práticas |
|---|---|---|
| Excelência operacional | Conseguimos operar e evoluir com segurança? | infraestrutura como código, mudanças pequenas e reversíveis, runbooks, observabilidade |
| Segurança | Quem acessa o quê e como sabemos? | menor privilégio, rastreabilidade, criptografia, camadas de defesa (skill `aws-seguranca`) |
| Confiabilidade | O sistema se recupera sozinho? | Multi-AZ, auto scaling, backups testados, limites de serviço monitorados |
| Eficiência de desempenho | Usamos o recurso certo? | serviços gerenciados, serverless onde couber, cache, CDN, medir antes de escalar |
| Otimização de custos | Pagamos só pelo que gera valor? | dimensionamento certo, Savings Plans/Reserved, Spot para carga tolerante, desligar o ocioso, tags de custo |
| Sustentabilidade | Minimizamos recurso desperdiçado? | utilização alta, regiões e instâncias eficientes (Graviton), dados com ciclo de vida |

## Decisões de serviço

**Computação**
- **Lambda**: eventos e cargas intermitentes, sem servidor para gerenciar. Atenção a tempo máximo de execução, cold start e concorrência.
- **ECS/Fargate**: contêineres sem gerenciar máquinas; bom padrão para APIs Node/Bun (veja `containers`).
- **EKS**: quando já há Kubernetes ou muitos serviços e times.
- **EC2 com Auto Scaling Group**: controle total do sistema operacional ou software legado.

**Dados**
- **RDS** (Oracle, PostgreSQL, MySQL) ou **Aurora** para relacional gerenciado; Multi-AZ para disponibilidade, réplicas de leitura para escala de leitura. RDS for Oracle tem limitações de acesso ao sistema operacional e de opções; confira antes de migrar.
- **DynamoDB** para chave-valor com acesso previsível e escala alta; modele pelas consultas.
- **ElastiCache** para cache e sessão (Amazon AWS, cap. 8).
- **S3** para objetos e arquivos, com classes de armazenamento e regras de ciclo de vida (Amazon AWS, cap. 2 e 3).

**Integração**
- **SQS** para desacoplar e absorver picos; **SNS** para fan-out; **EventBridge** para eventos entre domínios; **Step Functions** para orquestrar fluxos longos.

**Borda e rede**
- **CloudFront** na frente de conteúdo estático e APIs (Amazon AWS, cap. 10); **Route 53** para DNS e roteamento por saúde ou latência (cap. 9).
- VPC com sub-redes públicas só para balanceador e NAT; aplicação e banco em sub-redes privadas, em pelo menos duas AZs.

## Alta disponibilidade e recuperação de desastres

Estratégias de DR, da mais barata à mais rápida ("Disaster Recovery in AWS" nos guias Associate e Professional):

| Estratégia | RTO/RPO típico | Custo |
|---|---|---|
| Backup e restauração | horas | baixo |
| Pilot light (núcleo mínimo ligado na outra região) | dezenas de minutos | médio-baixo |
| Warm standby (cópia reduzida rodando) | minutos | médio-alto |
| Multi-site ativo-ativo | quase zero | alto |

Defina RTO e RPO com o negócio antes de escolher. Backup que nunca foi restaurado não é backup.

## Arquitetura de referência para uma API TypeScript

```
Route 53 → CloudFront → ALB (sub-redes públicas, 2 AZs)
                          → ECS Fargate (sub-redes privadas, auto scaling)
                              → RDS (Multi-AZ, sub-rede privada)
                              → SQS → worker Fargate ou Lambda
Logs e métricas: CloudWatch | Segredos: Secrets Manager | Infra: CDK em TypeScript ou Terraform
```

Escreva a infraestrutura como código; o AWS CDK em TypeScript permite aplicar OOP e testes de unidade à própria infraestrutura.

## Custos (Amazon AWS, cap. 14)

- Tags obrigatórias (projeto, ambiente, dono) e orçamento com alerta no AWS Budgets.
- Revise o Cost Explorer mensalmente; NAT Gateway, transferência entre AZs e logs esquecidos costumam surpreender.
- Ambientes de desenvolvimento desligados fora do horário.

## Checklist de revisão

- [ ] Requisitos de disponibilidade, RTO e RPO escritos
- [ ] Recursos críticos em pelo menos duas AZs
- [ ] Banco e aplicação em sub-redes privadas
- [ ] Serviço gerenciado escolhido antes de montar à mão
- [ ] Auto scaling com métrica e limites definidos
- [ ] Backups automáticos e restauração testada
- [ ] Infraestrutura 100% em código, aplicada pelo pipeline
- [ ] Tags de custo, orçamento e alertas configurados
- [ ] Revisão de segurança feita com a skill `aws-seguranca`

## Fontes

Resumos e paráfrases; consulte os livros para os exemplos completos. As obras têm direitos autorais e não devem ser copiadas. Os guias de certificação refletem a versão do exame em que foram escritos; confira limites e preços na documentação atual.

- Jon Bonso, *AWS Certified Solutions Architect Associate SAA-C03* (Tutorials Dojo). Seções "AWS Basics" (infraestrutura global, Well-Architected, boas práticas), "Disaster Recovery in AWS" e "Deep Dive on AWS Services".
- Jon Bonso e Adrian Formaran, *AWS Certified Solutions Architect Professional*. Domínios 1 (complexidade organizacional), 2 (novas soluções), 3 (migração), 4 (controle de custo), 5 (melhoria contínua).
- *AWS Certified DevOps Engineer - Professional* (Adam Book), e *AWS Certified SysOps Administrator Associate*, para operação e automação.
- Steve M. Burnett, *AWS For Beginners*. Cap. 1 a 4 (fundamentos, EC2, computação em nuvem).
- *Amazon AWS: Descomplicando a computação na nuvem* (Casa do Código). Cap. 2 e 3 (S3), 4 a 6 (EC2), 7 (RDS), 8 (ElastiCache), 9 (Route 53), 10 (CloudFront), 13 (CloudWatch), 14 (custos). Parte do PDF é digitalizada.
- *AWS for Non-Engineers* e *AWS Certified Cloud Practitioner*, para explicar a arquitetura a quem não é técnico.

Documentação oficial: https://docs.aws.amazon.com/wellarchitected/

Skills relacionadas: `aws-seguranca`, `containers`, `ci-cd`, `modelagem-oracle`, `azure`.
