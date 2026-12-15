---
name: integracao-e-mensageria
description: Use ao integrar sistemas ou serviços por filas, tópicos e eventos (SQS, SNS, EventBridge, Service Bus, RabbitMQ, Kafka, Oracle AQ), ao garantir entrega confiável (outbox, consumidor idempotente, retry com DLQ), ao coordenar uma transação entre serviços (saga), ao versionar contratos de mensagem ou ao integrar com web services SOAP legados. Baseado em SOA Aplicado, DDD Referência (Evans) e nos guias AWS e Azure do acervo.
---

# Integração e mensageria

Integrar é aceitar que a rede falha, que o outro lado fica fora do ar e que a mesma mensagem pode chegar duas vezes. O objetivo é que o sistema continue correto mesmo assim.

## Quando usar

- Um serviço precisa avisar outro que algo aconteceu (pedido criado, pagamento aprovado).
- Uma operação lenta ou instável deve sair da requisição HTTP (e-mail, PDF, integração com parceiro).
- Uma regra de negócio atravessa dois ou mais serviços, cada um com seu banco.
- É preciso consumir ou expor um web service SOAP de um sistema antigo.

## Síncrono ou assíncrono

| Critério | Chamada síncrona (HTTP/gRPC) | Mensagem assíncrona |
|---|---|---|
| Quem chama precisa da resposta agora | Sim | Não |
| Acoplamento temporal | Os dois precisam estar no ar | Fila absorve a indisponibilidade |
| Picos de carga | Propagam para o chamado | Fila nivela a carga |
| Depuração | Simples | Exige id de correlação e rastreio |
| Consistência | Imediata (dentro de uma transação) | Eventual |

Regra prática: comece síncrono dentro de um monólito modular. Passe para mensagem quando houver indisponibilidade a absorver, pico a nivelar ou mais de um interessado no mesmo fato.

## Comando, evento e documento

- **Comando:** pede uma ação a um destinatário (`EmitirNotaFiscal`). Um consumidor, nome no imperativo, pode ser recusado.
- **Evento:** registra um fato que já aconteceu (`PedidoConfirmado`). Zero ou muitos consumidores, nome no passado, não se recusa um fato. É o evento de domínio do DDD atravessando o limite do contexto.
- **Documento:** carrega dados para quem precisa (uma cópia do cadastro).

Evento magro (só ids) obriga o consumidor a consultar de volta; evento gordo (com o estado) evita a consulta mas cria contrato maior. Escolha conscientemente e registre num ADR.

## Entrega confiável

1. **Outbox transacional.** Não grave no banco e publique na fila em dois passos soltos: se o processo cair no meio, um dos dois se perde. Grave a mudança de negócio e a mensagem numa tabela `OUTBOX` **na mesma transação Oracle**; um publicador lê a tabela, publica e marca como enviado.
2. **Pelo menos uma vez.** Quase todo broker entrega pelo menos uma vez. Assuma duplicatas.
3. **Consumidor idempotente.** Toda mensagem tem `messageId`. O consumidor grava os ids já processados (tabela `MENSAGEM_PROCESSADA` com chave única) na mesma transação do efeito; se o id já existe, confirma e ignora.
4. **Retry com backoff e DLQ.** Erro transitório (timeout, 503): tente de novo com espera exponencial e jitter, com limite. Erro permanente (mensagem inválida): mande direto para a fila de mensagens mortas (DLQ), com alarme e um procedimento de reprocessamento no runbook.
5. **Ordem.** Só garanta ordem onde a regra exigir, por chave (grupo de mensagens do SQS FIFO, partição do Kafka, sessão do Service Bus). Ordem global custa vazão.

```typescript
// Consumidor idempotente: o efeito e o registro do id na mesma transação
export class ConfirmarPagamentoHandler {
  constructor(private readonly uow: UnitOfWork) {}

  async handle(msg: Mensagem<PagamentoAprovado>): Promise<void> {
    await this.uow.transaction(async (tx) => {
      const novo = await tx.mensagens.registrarSeNova(msg.messageId); // INSERT com chave única
      if (!novo) return; // duplicata: nada a fazer
      const pedido = await tx.pedidos.porId(msg.payload.pedidoId);
      pedido.marcarComoPago(msg.payload.valor);
      await tx.pedidos.salvar(pedido);
    });
  }
}
```

## Saga: transação entre serviços

Não há transação distribuída prática entre bancos de serviços diferentes. Uma saga divide a operação em passos locais, cada um com uma **ação compensatória** (cancelar reserva, estornar pagamento).

- **Coreografia:** cada serviço reage a eventos e publica o próximo. Simples com 2 ou 3 passos; difícil de enxergar com mais.
- **Orquestração:** um orquestrador mantém o estado da saga e envia comandos. Melhor a partir de 4 passos ou quando o negócio quer ver o andamento.
- Projete compensações como regra de negócio, não como "desfazer": um e-mail enviado não volta; envia-se outro.
- Persista o estado da saga e faça cada passo idempotente.

## Contrato de mensagem

- Envelope fixo: `messageId`, `type`, `version`, `occurredAt` (ISO 8601 UTC), `correlationId`, `causationId`, `payload`.
- Valide o payload com schema (Zod, JSON Schema) na entrada do consumidor.
- Evolua só de forma compatível: campo novo opcional, nunca renomeie nem remova. Mudança incompatível vira `type` ou `version` nova, publicada em paralelo até os consumidores migrarem.
- Documente os eventos (AsyncAPI ou uma tabela em `docs/`), com produtor e consumidores.

## Escolha do broker

| Necessidade | Opções |
|---|---|
| Fila simples gerenciada | SQS (AWS), Azure Queue Storage |
| Um fato para vários assinantes | SNS + SQS, EventBridge, Service Bus Topics |
| Log de eventos com releitura | Kafka, Kinesis, Event Hubs |
| Fila no próprio Oracle, na mesma transação | Oracle Advanced Queuing (AQ / Transactional Event Queues) |
| Fila local de jobs em Node | BullMQ (Redis) |

Oracle AQ dispensa a outbox quando produtor e fila estão no mesmo banco, porque o enfileiramento participa da transação.

## SOAP e web services legados

- Isole o SOAP num adaptador (camada anticorrupção): o domínio não conhece WSDL nem XML.
- Gere o cliente a partir do WSDL (`soap` no Node) e mapeie para tipos de domínio.
- Timeout explícito, retry só em operações idempotentes e circuit breaker se o parceiro for instável.
- Guarde exemplos reais de requisição e resposta para testes de contrato.

## Observabilidade

- Propague `correlationId` (ou `traceparent`) do HTTP para a mensagem e para os logs do consumidor.
- Meça: profundidade da fila, idade da mensagem mais antiga, taxa de erro, tamanho da DLQ.

## Saída esperada

Para um desenho: diagrama de sequência em Mermaid com produtores, filas e consumidores; contrato de cada mensagem; estratégia de idempotência, retry e DLQ; compensações da saga. Para uma revisão: cada risco (perda, duplicata, ordem, acoplamento) com o arquivo e a correção.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *SOA Aplicado: Integrando com web services e além* (Casa do Código). Web services SOAP e REST, contratos, serviços e integração por mensagens.
- *Domain-Driven Design Referência* (Eric Evans). Eventos de domínio, contextos delimitados e camada anticorrupção.
- *AWS Certified Developer Associate* e *AWS Certified Solutions Architect Associate SAA-C03* (Jon Bonso e outros). SQS padrão e FIFO, SNS, EventBridge, visibilidade, DLQ.
- *Azure: Coloque suas plataformas e serviços no cloud* (Casa do Código). Filas e serviços de mensagem no Azure.

Skills e agentes relacionados: `arquitetura-ddd`, `api-rest`, `modelagem-oracle`, `aws-arquitetura`, `azure`, agentes `arquiteto`, `teste-integracao` e `teste-contrato`.
