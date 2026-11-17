---
name: azure
description: Use ao hospedar ou revisar uma aplicação no Microsoft Azure (App Service, Container Apps, Functions/WebJobs, Azure SQL, Cosmos DB, Table Storage, Redis Cache, AI Search, VMs), ao escolher entre esses serviços ou ao automatizar o deploy no Azure. Baseado em Azure - Coloque suas plataformas e serviços no cloud (Casa do Código).
---

# Microsoft Azure

O Azure oferece os mesmos blocos de outras nuvens: computação gerenciada, bancos relacionais e de documentos, cache, filas e busca. A decisão importante é a mesma da AWS: use o serviço gerenciado mais simples que atende ao requisito e descreva tudo como código. O livro de referência é anterior a alguns serviços atuais; a skill indica o nome atual quando o serviço mudou.

## Quando usar

- Publicar uma API ou site Node/Bun no Azure.
- Escolher banco, cache ou busca para uma aplicação no Azure.
- Mover rotinas em background ou agendadas para a nuvem.
- Comparar uma arquitetura Azure com a equivalente na AWS.

## Conceitos de organização (cap. 2 e 3)

- **Assinatura** é a fronteira de cobrança; **grupo de recursos** agrupa o que tem o mesmo ciclo de vida (um ambiente de um sistema). Apague o grupo e tudo dentro some.
- Padronize nomes e tags (projeto, ambiente, dono) desde o primeiro recurso.
- Acesso por Microsoft Entra ID (antigo Azure AD) com RBAC; aplicações usam **Managed Identity**, sem senha nem chave no código.
- Segredos no **Key Vault**, referenciados pela configuração do serviço.

## Escolha de serviços

| Necessidade | Serviço | Livro | Observação |
|---|---|---|---|
| API ou site | App Service (Web App) | cap. 4 | slots de deploy permitem troca blue-green |
| Contêineres sem gerenciar cluster | Container Apps | (atual) | escala por HTTP ou fila, inclusive para zero |
| Kubernetes | AKS | (atual) | só quando há muitos serviços e times (veja `containers`) |
| Rotinas em background | WebJobs | cap. 5 | hoje prefira Azure Functions ou Container Apps Jobs |
| Cache e sessão | Azure Cache for Redis | cap. 6 | |
| Chave-valor barato | Table Storage | cap. 7 | modele pela chave de partição e de linha |
| Busca textual | Azure AI Search (antigo Azure Search) | cap. 8 | |
| Documentos | Cosmos DB (antigo DocumentDB) | cap. 9 | escolha a chave de partição pelo padrão de acesso |
| Relacional | Azure SQL Database | cap. 10 | Oracle no Azure: Oracle Database@Azure ou VM |
| Controle total do SO | Máquinas virtuais | cap. 11 | aplique a skill `linux-servidor` |

## Deploy de uma API TypeScript

1. Infraestrutura em **Bicep** ou Terraform, versionada no repositório.
2. Pipeline (GitHub Actions ou Azure DevOps) que gera a imagem ou o pacote uma vez e o promove entre ambientes (veja `ci-cd`).
3. Login do pipeline no Azure por **OIDC (federated credentials)**, sem segredo de service principal guardado.
4. Configuração por *app settings* com referências ao Key Vault; a aplicação lê `process.env`.
5. Application Insights ligado para logs, métricas e rastreamento distribuído.

```bicep
resource app 'Microsoft.Web/sites@2023-01-01' = {
  name: 'api-pedidos-${ambiente}'
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {
    serverFarmId: plano.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'NODE|22-lts'
      appSettings: [
        { name: 'DB_PASSWORD', value: '@Microsoft.KeyVault(SecretUri=${segredoDb.properties.secretUri})' }
      ]
    }
  }
}
```

## Equivalência rápida com a AWS

| AWS | Azure |
|---|---|
| IAM role | Managed Identity + RBAC |
| Secrets Manager | Key Vault |
| ECS/Fargate | Container Apps |
| Lambda | Functions |
| S3 | Blob Storage |
| DynamoDB | Cosmos DB / Table Storage |
| CloudWatch | Azure Monitor / Application Insights |
| CloudFormation / CDK | Bicep / ARM |

## Checklist

- [ ] Grupos de recursos por sistema e ambiente; tags padronizadas
- [ ] Infraestrutura em Bicep ou Terraform, aplicada pelo pipeline
- [ ] Aplicações com Managed Identity; segredos no Key Vault
- [ ] HTTPS obrigatório e TLS mínimo 1.2
- [ ] Application Insights e alertas configurados
- [ ] Banco com backup automático e restauração testada
- [ ] Orçamento e alerta de custo na assinatura

## Fontes

Resumos e paráfrases; consulte o livro para os exemplos completos. A obra tem direitos autorais e não deve ser copiada. Alguns serviços do livro mudaram de nome ou foram substituídos; confira na documentação atual.

- *Azure: Coloque suas plataformas e serviços no cloud* (Casa do Código). Cap. 1 (computação em nuvem), 2 (conhecendo o Azure), 3 (assinatura e ferramentas), 4 (Web App), 5 (WebJobs), 6 (Redis Cache), 7 (Tables), 8 (Azure Search), 9 (DocumentDB), 10 (SQL Server), 11 (máquinas virtuais).
- *AWS For Beginners*, cap. 3 (modelos IaaS, PaaS, SaaS e serverless), para comparar provedores.

Documentação oficial: https://learn.microsoft.com/azure/ e o Azure Well-Architected Framework.

Skills relacionadas: `aws-arquitetura`, `containers`, `ci-cd`, `linux-servidor`.
