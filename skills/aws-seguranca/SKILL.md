---
name: aws-seguranca
description: Use ao revisar ou criar políticas IAM, papéis e permissões na AWS, ao proteger dados com KMS e criptografia, ao configurar auditoria e detecção (CloudTrail, GuardDuty, Security Hub, Config), ao isolar redes (security groups, VPC endpoints) ou ao responder a um incidente na conta. Baseado no guia AWS Certified Security Specialty (Tutorials Dojo) e nos demais livros de AWS.
---

# Segurança na AWS

Na AWS vale o **modelo de responsabilidade compartilhada**: a AWS protege a infraestrutura física e os serviços; você protege o que configura sobre ela, como identidades, permissões, rede, dados e código. A maior parte dos incidentes na nuvem vem de configuração: chave de acesso vazada, bucket público, política com `*`. Esta skill organiza a revisão pelos cinco domínios do guia Security Specialty.

## Quando usar

- Criar ou revisar uma política IAM, um papel de serviço ou um acesso entre contas.
- Revisar uma arquitetura antes de ir para produção (junto com `aws-arquitetura`).
- Credencial vazou, custo disparou sem motivo ou alerta do GuardDuty.
- Guardar dados pessoais (LGPD) ou dados financeiros na AWS.

## Regras que não se negociam

1. **Nenhum segredo no código, no repositório, na imagem ou na variável de pipeline em texto**. Use Secrets Manager ou Parameter Store (SecureString) e leia em tempo de execução.
2. **Sem chaves de acesso de longa duração** para aplicações. Use papéis: task role no ECS, execution role na Lambda, instance profile no EC2, OIDC no GitHub Actions.
3. **Menor privilégio**: comece sem permissão e acrescente só o que falhou por falta dela. Ações e recursos específicos, nunca `"Action": "*"` com `"Resource": "*"`.
4. **Conta root** só com MFA, sem chaves de acesso, guardada para emergências (AWS For Beginners, cap. 5 a 7).
5. **Tudo auditado**: CloudTrail ligado em todas as regiões, com logs em conta separada.

## 1. Identidade e acesso (domínio 4)

- Pessoas entram por IAM Identity Center (SSO) com MFA; nada de usuário IAM por pessoa.
- Separe ambientes por conta (AWS Organizations) e limite o que cada conta pode fazer com SCPs.
- Prefira condições na política: `aws:SourceVpc`, `aws:PrincipalOrgID`, `aws:RequestedRegion`, tags.
- Use IAM Access Analyzer para achar acesso externo e gerar políticas a partir do uso real.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "LerPedidosDoBucketDoServico",
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::pedidos-prod/entrada/*"
  }]
}
```

## 2. Proteção de dados (domínio 5)

- Criptografia em repouso com KMS em S3, EBS, RDS, DynamoDB e filas; chaves gerenciadas pelo cliente quando for preciso controlar política e rotação.
- Criptografia em trânsito: TLS em todo lugar, `aws:SecureTransport` exigido nas políticas de bucket.
- S3 com Block Public Access ligado na conta; compartilhe por URL pré-assinada ou CloudFront com OAC.
- No RDS for Oracle, avalie TDE e criptografia nativa de rede; usuário da aplicação sem privilégios de DBA (veja `modelagem-oracle`).

## 3. Segurança de infraestrutura (domínio 3)

- Security groups mínimos, referenciando outros security groups em vez de faixas de IP.
- Banco e aplicação em sub-redes privadas; acesso administrativo por Systems Manager Session Manager, não por SSH aberto.
- VPC endpoints para S3, DynamoDB e Secrets Manager, evitando tráfego pela internet.
- WAF e Shield na borda para APIs públicas; limite de taxa no API Gateway ou no ALB.

## 4. Registro e monitoramento (domínio 2)

- CloudTrail (organização inteira), AWS Config com regras de conformidade, GuardDuty e Security Hub ligados.
- Alarmes para: login root, mudança em política IAM, desligamento do CloudTrail, criação de chave de acesso.
- Logs de aplicação sem dados sensíveis (CPF, cartão, token). Mascare antes de gravar.

## 5. Resposta a incidentes (domínio 1)

1. Contenha: desative a chave ou revogue a sessão do papel; isole a instância com um security group sem regras.
2. Preserve evidências: snapshot de disco e cópia dos logs antes de destruir qualquer coisa.
3. Investigue pelo CloudTrail o que a credencial fez.
4. Corrija a causa e escreva o runbook para a próxima vez.

## Checklist de revisão

- [ ] Nenhum segredo no código, nas imagens ou nos logs; segredos no Secrets Manager
- [ ] Aplicações usam papéis, sem chaves de acesso estáticas; CI usa OIDC
- [ ] Políticas sem `*` em ação e recurso; Access Analyzer sem achados
- [ ] Root com MFA e sem chaves; pessoas por SSO com MFA
- [ ] Criptografia em repouso e em trânsito em todos os dados
- [ ] S3 Block Public Access ligado
- [ ] Banco em sub-rede privada; acesso administrativo sem SSH público
- [ ] CloudTrail, Config, GuardDuty e Security Hub ligados e com alertas
- [ ] Runbook de incidente existe e foi ensaiado

## Fontes

Resumos e paráfrases; consulte os livros para os exemplos completos. As obras têm direitos autorais e não devem ser copiadas. Confira serviços e limites na documentação atual da AWS.

- Jon Bonso e Carlo Acebedo, *AWS Certified Security Specialty Exam* (Tutorials Dojo). Domínios 1 (resposta a incidentes), 2 (registro e monitoramento), 3 (segurança de infraestrutura), 4 (identidade e acesso), 5 (proteção de dados) e as "AWS Cheat Sheets".
- Jon Bonso, *AWS Certified Solutions Architect Associate SAA-C03*. Seção "AWS Security and Compliance" e security groups e NACLs.
- Steve M. Burnett, *AWS For Beginners*. Cap. 5 (conta root), 6 (credenciais e chaves de acesso), 7 (MFA).
- *OAuth 2.0: Proteja suas aplicações com o Spring Security OAuth2* (Casa do Código), para autenticação de APIs.

Documentação oficial: https://docs.aws.amazon.com/security/ e o pilar de segurança do Well-Architected.

Skills relacionadas: `aws-arquitetura`, `ci-cd`, `containers`, `linux-servidor`, `revisao-de-codigo`.
