---
name: tempo-real
description: Use ao construir funcionalidades em tempo real (notificações, chat, painel ao vivo, colaboração, acompanhamento de pedido) com WebSocket, Server-Sent Events ou long polling em Node/Bun, ao escolher entre eles, usar Socket.IO, escalar conexões em várias instâncias com pub/sub, tratar reconexão, autenticação da conexão e backpressure. Baseado em Aplicações web real time com Node.js, Comunicação de Dados e Redes (Forouzan), Desconstruindo a Web e Canivete suíço do desenvolvedor Node.
---

# Tempo real

Tempo real é o servidor avisar o cliente sem esperar uma pergunta. O difícil não é abrir a conexão; é mantê-la viva, saber quem está do outro lado e continuar funcionando com várias instâncias.

## Quando usar

- Notificação, chat, painel com métricas ao vivo, status de um processo longo.
- Edição colaborativa ou presença ("fulano está digitando").
- Substituir um polling a cada poucos segundos que está pesando no servidor.

Antes, pergunte: o usuário perceberia diferença com um polling a cada 30 s? Se não, polling simples é mais barato de operar.

## Escolha a técnica

| Técnica | Direção | Bom para | Cuidados |
|---|---|---|---|
| Polling | Cliente pergunta | Atualização rara, poucos clientes | Carga desperdiçada |
| Long polling | Cliente pergunta, servidor segura a resposta | Ambientes que bloqueiam WebSocket | Uma requisição por mensagem |
| **SSE** (`EventSource`) | Servidor → cliente | Notificações, feeds, progresso | Só texto; reconexão e `Last-Event-ID` nativos; funciona sobre HTTP comum |
| **WebSocket** | Bidirecional | Chat, colaboração, jogos | Protocolo próprio; proxies e balanceadores precisam suportar upgrade |
| WebTransport | Bidirecional, sobre HTTP/3 | Casos de baixa latência | Suporte ainda irregular |

Regra prática: se só o servidor fala, use **SSE**. Se os dois falam com frequência, **WebSocket**.

## Implementação em Node/Bun

- **SSE:** resposta com `Content-Type: text/event-stream`, `Cache-Control: no-cache` e eventos `id:`/`event:`/`data:`. Envie um comentário (`: ping`) a cada 15 a 30 s para manter proxies abertos.
- **WebSocket:** `ws` no Node; no Bun, `Bun.serve({ websocket })` nativo. Socket.IO quando precisar de salas, confirmação de entrega e fallback automático, sabendo que o cliente também precisa ser Socket.IO.
- Defina um protocolo de mensagens tipado e versionado, validado com schema na entrada:

```typescript
type MensagemCliente =
  | { tipo: "inscrever"; canal: string }
  | { tipo: "enviar"; canal: string; texto: string; idCliente: string };

type MensagemServidor =
  | { tipo: "evento"; canal: string; id: string; dados: unknown }
  | { tipo: "erro"; codigo: string };
```

- Mantenha a regra de negócio fora do handler da conexão: o handler traduz a mensagem para um caso de uso, igual a um controlador HTTP.

## Autenticação e autorização da conexão

- Autentique no handshake: cookie de sessão (mesmo domínio) ou um token curto de uso único obtido por HTTP antes de conectar. Evite token longo na query string, que vai para logs.
- Autorize cada **inscrição em canal** e cada mensagem recebida, não só a conexão. O usuário pode ouvir o canal `pedido:123`?
- Encerre a conexão quando a sessão expirar.

## Escalar para várias instâncias

Uma conexão vive numa instância só. Para um evento chegar a clientes conectados em outras instâncias:

- Publique os eventos num barramento (Redis pub/sub, adaptador Redis do Socket.IO, NATS, ou Oracle AQ/TEQ se o evento nasce no banco) e cada instância repassa aos seus clientes.
- O balanceador precisa suportar upgrade de WebSocket e timeouts longos (ALB, Nginx com `proxy_read_timeout`). Sticky session só é necessária para long polling do Socket.IO.
- Estado de presença e salas fica no barramento ou num armazenamento compartilhado, não na memória da instância.
- Planeje o limite de conexões por instância (descritores de arquivo, memória por conexão) e meça.

## Confiabilidade

- **Reconexão no cliente** com backoff exponencial e jitter; o `EventSource` já reconecta sozinho.
- **Retomada:** cada evento tem `id` crescente; ao reconectar, o cliente informa o último recebido e o servidor reenvia o que faltou (de uma tabela ou stream com retenção curta).
- **Pode chegar duas vezes ou fora de ordem:** o cliente ignora ids já vistos.
- **Heartbeat** nos dois sentidos para detectar conexão morta (ping/pong do WebSocket).
- **Backpressure:** se o cliente é lento, `socket.bufferedAmount` cresce. Defina um limite; acima dele, descarte eventos substituíveis (posição, cotação) ou desconecte.
- A interface mostra o estado da conexão (conectado, reconectando, offline) e não perde o que o usuário digitou.

## Testes

- Unidade: o protocolo (parse, validação) e os casos de uso, sem socket.
- Integração: suba o servidor, conecte um cliente real (`ws` ou `EventSource` do Node) e verifique inscrição, autorização negada e retomada após queda.
- Carga: k6 tem suporte a WebSocket; meça conexões simultâneas, latência de entrega e memória por conexão (agente `teste-desempenho`).

## Saída esperada

Técnica escolhida com o motivo, protocolo de mensagens tipado, diagrama de sequência (conexão, inscrição, evento, reconexão), estratégia de escala entre instâncias e os limites medidos ou a medir.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Aplicações web real time com Node.js* (Casa do Código). WebSocket, Socket.IO, salas e integração com Redis em Node.
- *Comunicação de Dados e Redes de Computadores* (Behrouz A. Forouzan). TCP, conexões persistentes, controle de fluxo e congestionamento.
- *Desconstruindo a Web* (Casa do Código). HTTP, proxies, cabeçalhos e o caminho de uma requisição.
- *Canivete suíço do desenvolvedor Node* (Casa do Código). Streams, eventos e ferramentas do ecossistema Node.

Skills e agentes relacionados: `redes-e-http`, `typescript-node`, `integracao-e-mensageria`, `autenticacao-e-autorizacao`, `pwa-e-performance-percebida`, agente `teste-desempenho`.
