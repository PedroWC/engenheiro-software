---
description: Analisa o projeto, propõe um plano de testes por tipo e, após aprovação, delega a escrita de cada tipo de teste ao agente teste-* correspondente.
argument-hint: "[caminho do projeto, módulo ou lista de tipos de teste]"
---

Planeje e escreva os testes do projeto em `$ARGUMENTS` (se vazio, o diretório atual).

1. Se `$ARGUMENTS` já listar tipos de teste e alvos (ex.: "unitario src/dominio, integracao repositorios"), pule para o passo 3 com essa lista.
2. Acione o agente `teste-seletor` para analisar o repositório. Mostre ao usuário o plano que ele devolver, incluindo os pré-requisitos (dependências a instalar, costuras de design, Docker), e **espere a aprovação**. O usuário pode tirar, incluir ou reordenar itens e dizer se autoriza instalar dependências e aplicar as costuras.
3. Para cada item aprovado, na ordem do plano, acione o agente escritor correspondente:
   `teste-caracterizacao`, `teste-unitario`, `teste-integracao`, `teste-plsql`, `teste-contrato`,
   `teste-aceitacao-bdd`, `teste-e2e`, `teste-propriedades`, `teste-seguranca`, `teste-desempenho`, `teste-mutacao`.
   Passe a cada um: os alvos, a pasta de destino, o runner detectado, o que o usuário autorizou (instalar, aplicar costuras, subir contêiner) e os builders e dublês já criados pelos agentes anteriores, para reaproveitar em vez de duplicar.
   Itens independentes (por exemplo, unitários de módulos diferentes) podem rodar em paralelo. `teste-mutacao` roda por último, depois que os unitários do módulo existirem.
4. Depois de cada agente, rode a suíte afetada e confirme o resultado antes de passar ao próximo. Se algo falhar, mostre a falha ao usuário antes de continuar.
5. Ao final, apresente uma tabela com tipo, arquivos criados, comando para rodar, resultado (passou, falhou, não rodou e por quê), e as pendências `[A CONFIRMAR]` e costuras sugeridas, agrupadas por pergunta para o usuário.

Não altere código de produção, não instale dependências e não faça commit nem push sem pedido explícito.
