---
name: redes-e-http
description: Use ao diagnosticar lentidão, timeouts ou falhas de conexão, ao entender o caminho de uma requisição (DNS, TCP, TLS, HTTP, proxies, CDN), ou ao configurar timeouts, keep-alive, cache e retries em clientes e servidores. Baseado em Comunicação de Dados e Redes de Computadores (Forouzan) e Desconstruindo a Web (Casa do Código).
---

# Redes e HTTP

Quando "a API está lenta", o tempo pode estar em qualquer camada entre o cliente e o banco. Esta skill dá o mapa do caminho de uma requisição e um roteiro para medir cada etapa antes de mudar código.

## Quando usar

- Requisições lentas, intermitentes, com `ECONNRESET`, `ETIMEDOUT`, `ENOTFOUND` ou 502/504.
- Configurar timeouts, pool de conexões, keep-alive e retries num serviço Node/Bun.
- Explicar ou revisar cache HTTP, CDN, proxy reverso ou balanceador.
- Entender por que algo funciona localmente e falha em produção (DNS, firewall, TLS, MTU).

## O caminho de uma requisição

1. **DNS**: o nome vira IP (cache do SO, resolvedor, TTL). Falhas: `ENOTFOUND`, TTL alto depois de migração.
2. **TCP**: *handshake* de três vias (1 RTT). Falhas: porta fechada (`ECONNREFUSED`), firewall descartando (timeout).
3. **TLS**: negociação e certificado (1 RTT no TLS 1.3). Falhas: certificado expirado, cadeia incompleta, SNI, relógio errado.
4. **HTTP**: requisição e resposta. HTTP/1.1 com keep-alive, HTTP/2 multiplexa várias requisições numa conexão, HTTP/3 usa QUIC sobre UDP.
5. **Intermediários**: CDN, balanceador, proxy reverso (nginx), API gateway. Cada um tem seu próprio timeout e pode responder 502/504.
6. **Aplicação e banco**: tempo de processamento, pool de conexões ao Oracle, consultas.

As camadas do modelo TCP/IP (enlace, rede, transporte, aplicação) ajudam a localizar: problema de rota é rede (IP), de conexão é transporte (TCP), de status/cabeçalho é aplicação (HTTP).

## Roteiro de diagnóstico

1. **Reproduza e meça por fase**: `curl -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n' -o /dev/null -s URL`.
2. DNS: `dig nome` / `nslookup`; compare com o IP esperado e o TTL.
3. Conectividade: `nc -vz host porta`, `traceroute`/`mtr` para perda e latência por salto.
4. TLS: `openssl s_client -connect host:443 -servername host` (validade, cadeia).
5. HTTP: `curl -v` para cabeçalhos, redirecionamentos e status; confira qual intermediário respondeu.
6. Aplicação: tempo do handler nos logs/traces (OpenTelemetry), tempo de espera por conexão no pool, tempo da consulta.
7. Só depois de achar a fase lenta, mude a configuração ou o código daquela fase.

## Regras para serviços

- **Todo I/O de rede tem timeout** (conexão e total). Em `fetch`: `signal: AbortSignal.timeout(ms)`. Sem timeout, uma dependência lenta esgota o servidor.
- **Timeouts em cascata decrescem** de fora para dentro: o do balanceador maior que o da aplicação, que é maior que o das chamadas que ela faz.
- **Reuse conexões**: keep-alive e um pool por destino (o `fetch` do Node usa o undici com pool; ajuste `connections` se necessário). No Oracle, pool do `node-oracledb` dimensionado pelo número de requisições simultâneas, não pelo número de usuários.
- **Retry só em erro transitório** (timeout de conexão, 503, 429) e só em operações idempotentes, com *backoff* exponencial e *jitter*, e um limite. Respeite `Retry-After`.
- **Circuit breaker** para dependências instáveis: falhe rápido em vez de empilhar requisições.
- **Cache HTTP**: `Cache-Control: max-age`, `ETag`/`If-None-Match` com 304; `private` para dados do usuário; `no-store` para dados sensíveis.
- **Compressão** (gzip/brotli) de respostas de texto; não comprima o que já é comprimido.
- Payloads pequenos: pagine, selecione campos, evite N chamadas em série onde uma em lote resolve.
- Propague o contexto de rastreio (`traceparent`) para ver a requisição inteira entre serviços.

## Saída esperada

A fase onde o tempo ou a falha está (com a medição que mostra isso), a causa provável, e a mudança proposta com os valores de timeout, pool ou cache. Se não houver medição, diga o comando para obtê-la antes de recomendar.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- Behrouz A. Forouzan, *Comunicação de Dados e Redes de Computadores* (McGraw-Hill). Modelos de camadas, endereçamento IP, TCP e UDP, controle de congestionamento, DNS e protocolos de aplicação.
- *Desconstruindo a Web: As tecnologias por trás de uma requisição* (Casa do Código). O caminho de uma requisição do navegador ao servidor: DNS, TCP, TLS, HTTP, cache e proxies.

Skills relacionadas: `api-rest`, `typescript-node`, `algoritmos-e-complexidade`, `tempo-real`.
