---
name: autenticacao-e-autorizacao
description: Use ao implementar login, sessão, JWT, OAuth 2.0 ou OpenID Connect (authorization code com PKCE, client credentials, refresh token), hash de senha, MFA, controle de acesso por papel (RBAC) ou por atributo (ABAC) e checagem de dono do recurso em Node/Bun. Baseado em OAuth 2.0 com Spring Security (Casa do Código), Desconstruindo a Web e AWS Security Specialty (Bonso).
---

# Autenticação e autorização

Autenticação responde "quem é você?". Autorização responde "você pode fazer **isto** com **este** recurso?". A maioria das falhas graves está na segunda pergunta, feita pela metade.

## Quando usar

- Construir o login de uma aplicação ou API.
- Integrar com um provedor de identidade (Keycloak, Entra ID, Cognito, Auth0, Google).
- Proteger chamadas entre serviços.
- Desenhar perfis, permissões e regras de acesso.

Para revisar ou testar o que já existe, use também os agentes `revisor-de-seguranca` e `teste-seguranca`.

## Decida primeiro: sessão ou token

| Cenário | Recomendação |
|---|---|
| App web servido pelo mesmo domínio da API | Sessão no servidor com cookie `HttpOnly`, `Secure`, `SameSite=Lax` |
| SPA ou app mobile com provedor de identidade | OIDC com authorization code + PKCE; no web, de preferência padrão BFF (o back-end guarda os tokens e o navegador só tem cookie) |
| Serviço chamando serviço | OAuth 2.0 client credentials, ou mTLS dentro da rede |
| Parceiro externo chamando a API | Client credentials com escopos, ou chave de API com rotação |

Não guarde access token em `localStorage`: qualquer XSS o rouba. Não invente protocolo: use OIDC e uma biblioteca mantida (`openid-client`, `jose`).

## OAuth 2.0 e OpenID Connect

- **Papéis:** dono do recurso (usuário), cliente (app), servidor de autorização (emite tokens), servidor de recurso (sua API).
- **Fluxos que valem hoje:** authorization code com PKCE para qualquer app de usuário; client credentials para máquina. Os fluxos implícito e de senha estão descontinuados.
- **OIDC** acrescenta o `id_token` (quem é o usuário) ao OAuth (o que o app pode acessar). O `id_token` é para o cliente; a API recebe o `access_token`.
- **Escopos** limitam o que o cliente pode pedir (`pedidos:ler`). Não substituem a autorização por recurso.
- **Refresh token:** rotativo (cada uso gera um novo e invalida o anterior), guardado só no servidor ou em armazenamento seguro do dispositivo.

## Validar um JWT na API

Em toda requisição, sem exceção:

1. Assinatura com a chave pública do emissor (JWKS com cache); recuse `alg: none` e fixe os algoritmos aceitos.
2. `iss` igual ao emissor esperado e `aud` igual a esta API.
3. `exp` e `nbf`, com tolerância de relógio pequena (até 60 s).
4. Escopos ou papéis exigidos pela rota.

```typescript
import { createRemoteJWKSet, jwtVerify } from "jose";

const jwks = createRemoteJWKSet(new URL(`${env.ISSUER}/.well-known/jwks.json`));

export async function autenticar(authorization: string | undefined): Promise<Principal> {
  const token = authorization?.replace(/^Bearer /, "");
  if (!token) throw new NaoAutenticado();
  const { payload } = await jwtVerify(token, jwks, {
    issuer: env.ISSUER,
    audience: env.API_AUDIENCE,
    algorithms: ["RS256", "ES256"],
  });
  return Principal.deClaims(payload); // valida o formato dos claims com schema
}
```

Access token curto (5 a 15 min). JWT não se revoga sozinho: para revogação imediata, use sessão no servidor ou uma lista de bloqueio consultada na validação.

## Senhas, quando a aplicação guarda credenciais

- Hash com Argon2id (ou bcrypt com custo ≥ 12). Nunca MD5, SHA-1 ou SHA-256 puro. No Bun, `Bun.password.hash`.
- Mensagem de erro única ("usuário ou senha inválidos") e o mesmo tempo de resposta nos dois casos.
- Limite de tentativas por conta e por IP; MFA (TOTP ou WebAuthn/passkeys) para perfis sensíveis.
- Recuperação de senha com token aleatório de uso único, curto e guardado como hash.

## Autorização

1. **Negue por padrão.** Rota sem regra explícita retorna 403.
2. **Verifique no servidor, no caso de uso,** não só no front-end nem só no roteador.
3. **Dono do recurso.** Para cada leitura ou escrita por id, confira se o usuário pode acessar **aquele** registro. Ausência disso é IDOR, a falha mais comum em APIs.
4. **RBAC** (papéis: `admin`, `atendente`) é suficiente quando as regras são estáveis. **ABAC** (atributos: filial do usuário igual à filial do pedido, valor abaixo do limite) quando a regra depende dos dados.
5. Modele a política como objeto de domínio testável, não como `if` espalhado:

```typescript
export class PoliticaDePedido {
  podeCancelar(quem: Principal, pedido: Pedido): boolean {
    if (quem.temPapel("admin")) return true;
    return pedido.clienteId === quem.clienteId && pedido.estaAberto();
  }
}
```

6. No Oracle, filtre por dono já na consulta (`WHERE cliente_id = :clienteId`) e, se houver exigência regulatória, considere VPD (Virtual Private Database) como segunda camada.

## Proteções em volta

- CSRF: com cookie de sessão, use `SameSite` e token anti-CSRF em formulários.
- CORS restrito às origens conhecidas; nunca `*` com credenciais.
- Logs de autenticação (sucesso, falha, troca de senha, mudança de papel) sem senha nem token.
- Segredos de cliente OAuth em cofre (Secrets Manager, Key Vault), nunca no repositório.
- Na AWS, identidades federadas (Cognito, IAM Identity Center) em vez de usuários IAM com chave fixa.

## Saída esperada

Para um desenho: fluxo escolhido com diagrama de sequência em Mermaid, onde ficam os tokens, como a API valida, matriz de permissões (papel × ação × condição) e casos de teste de autorização. Para uma revisão: cada falha com o arquivo, o ataque possível e a correção.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *OAuth 2.0: Proteja suas aplicações com o Spring Security OAuth2* (Casa do Código). Papéis, fluxos de concessão, tokens e escopos; os conceitos valem para qualquer stack.
- *Desconstruindo a Web* (Casa do Código). Cookies, cabeçalhos, HTTPS e o caminho de uma requisição.
- *AWS Certified Security Specialty* (Jon Bonso e Carlo Acebedo). Federação de identidade, Cognito, IAM e gestão de segredos.

Skills e agentes relacionados: `api-rest`, `aws-seguranca`, `typescript-node`, `modelagem-oracle`, agentes `revisor-de-seguranca`, `teste-seguranca` e `doc-seguranca`.
