---
name: api-rest
description: Use ao projetar, implementar ou revisar uma API HTTP/REST, incluindo recursos e URIs, métodos e códigos de status, paginação, erros, versionamento, idempotência, cache e autenticação com OAuth 2.0. Baseado em REST (Casa do Código), Construindo API REST com Node JS, OAuth 2.0 e Desconstruindo a Web.
---

# APIs REST

Uma API é um contrato público com clientes que você não controla. Projete o contrato antes do código, mantenha-o consistente e evolua sem quebrar quem já usa.

## Quando usar

- Desenhar endpoints novos ou um serviço inteiro.
- Revisar uma API existente (consistência, status, erros, segurança).
- Implementar a API em Node/Bun (Fastify, Express, Hono, Elysia).
- Configurar autenticação e autorização com OAuth 2.0 / OpenID Connect.

## Recursos e URIs

- URIs nomeiam **recursos** (substantivos no plural): `/pedidos`, `/pedidos/{id}`, `/pedidos/{id}/itens`. O verbo é o método HTTP.
- Ações que não são CRUD viram sub-recurso ou recurso de processo: `POST /pedidos/{id}/cancelamento`.
- Identificadores estáveis e opacos (UUID/ULID); não exponha a sequence do Oracle se ela revelar volume.
- Filtros, ordenação e campos por query string: `?status=aberto&ordem=-criadoEm&campos=id,total`.
- JSON com `camelCase` consistente; datas em ISO 8601 UTC; dinheiro como string decimal ou inteiro em centavos, nunca float.

## Métodos e status

| Método | Uso | Seguro | Idempotente | Sucesso típico |
|---|---|---|---|---|
| GET | Ler | sim | sim | 200 |
| POST | Criar ou processar | não | não | 201 + `Location`, ou 202 se assíncrono |
| PUT | Substituir inteiro | não | sim | 200 ou 204 |
| PATCH | Alterar parcialmente | não | não (pode ser) | 200 |
| DELETE | Remover | não | sim | 204 |

Erros: 400 entrada malformada, 401 sem autenticação, 403 sem permissão, 404 não existe, 409 conflito de estado/versão, 412 precondição (`If-Match`) falhou, 422 regra de negócio violada, 429 limite de taxa, 500 erro inesperado, 503 indisponível (com `Retry-After`).

## Regras do contrato

1. **Contrato primeiro**: descreva em OpenAPI 3.1 e gere tipos/validação a partir dele (ou derive o OpenAPI dos schemas Zod/TypeBox). O contrato é revisado como código.
2. **Erros num formato único**: Problem Details (RFC 9457) com `type`, `title`, `status`, `detail` e uma lista de erros por campo. Nunca vaze stack trace ou SQL.
3. **Paginação** por cursor (`?depois=<cursor>&limite=50`) para listas grandes; por offset só em listas pequenas. Sempre com limite máximo.
4. **Idempotência** em POST críticos (pagamentos): aceite `Idempotency-Key` e devolva a mesma resposta em repetições.
5. **Concorrência otimista**: `ETag` na leitura, `If-Match` na escrita, 412 se mudou. No Oracle, uma coluna de versão.
6. **Cache** com `Cache-Control` e `ETag`/`304` em recursos de leitura.
7. **Versionamento**: mudanças compatíveis (campo novo opcional, endpoint novo) não mudam versão. Mudança incompatível vira nova versão (`/v2` ou header de mídia), com prazo de descontinuação comunicado (`Deprecation`, `Sunset`). Nunca remova um campo sem versão nova.
8. **Hipermídia** quando ajudar o cliente a descobrir ações (links `self`, `next`); não é obrigatório para ser útil.

## Segurança

- HTTPS sempre; HSTS.
- **OAuth 2.0**: Authorization Code com PKCE para apps de usuário (web e mobile), Client Credentials para serviço a serviço. Não use o fluxo implícito nem o de senha.
- Tokens de acesso curtos; valide assinatura, `iss`, `aud`, `exp` e escopos em cada requisição. Refresh token rotativo e guardado com segurança.
- Autorização por recurso (o usuário pode ver **este** pedido?), não só por rota.
- Rate limiting, limite de tamanho do corpo, CORS restrito às origens conhecidas.
- Valide toda entrada contra o schema; SQL só com bind variables.

## Implementação em Node/Bun

- Camadas: rota/controlador (HTTP, validação, mapeamento de status) → caso de uso (regra) → repositório (Oracle). O controlador não contém regra de negócio.
- Um tratador de erros central que mapeia erros de domínio para Problem Details.
- Testes de contrato contra o OpenAPI (veja o agente `teste-contrato`) e testes de integração com o banco.
- Logs com id de correlação (`traceparent`/`X-Request-Id`) propagado para chamadas externas.

## Saída esperada

Para um design: tabela de endpoints (método, URI, corpo, respostas e erros), trecho OpenAPI, regras de autorização e a estratégia de versão. Para uma revisão: cada problema com o endpoint, a regra violada e a correção.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *REST: Construa APIs inteligentes de maneira simples* (Casa do Código). Recursos, métodos, status, hipermídia e boas práticas de design.
- *Construindo API REST com Node JS* (Casa do Código). Implementação, autenticação e testes de uma API em Node.
- *OAuth 2.0: Proteja suas aplicações com o Spring Security OAuth2* (Casa do Código). Papéis, fluxos de concessão e tokens; os conceitos valem para qualquer stack.
- *Desconstruindo a Web* (Casa do Código). HTTP, cabeçalhos, cache e o caminho de uma requisição.

Skills e agentes relacionados: `autenticacao-e-autorizacao`, `integracao-e-mensageria`, `typescript-node`, `redes-e-http`, `bdd`, agentes `doc-contrato-api` e `teste-contrato`.
