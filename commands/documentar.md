---
description: Analisa o projeto, propõe um plano de documentação e, após aprovação, delega a escrita de cada documento ao agente doc-* correspondente.
argument-hint: "[caminho do projeto ou lista de documentos]"
---

Documente o projeto em `$ARGUMENTS` (se vazio, o diretório atual).

1. Se `$ARGUMENTS` já listar documentos específicos (ex.: "readme, adr, openapi"), pule para o passo 3 com essa lista.
2. Acione o agente `doc-seletor` para analisar o repositório. Mostre ao usuário o plano que ele devolver e **espere a aprovação** (o usuário pode tirar, incluir ou reordenar itens).
3. Para cada documento aprovado, na ordem do plano, acione o agente redator correspondente:
   `doc-visao-produto`, `doc-requisitos`, `doc-historias-casos-uso`, `doc-regras-negocio-glossario`,
   `doc-arquitetura-c4`, `doc-adr`, `doc-modelo-dados`, `doc-contrato-api`, `doc-readme`,
   `doc-contributing`, `doc-changelog`, `doc-plano-testes`, `doc-deploy-runbook`, `doc-seguranca`.
   Passe a cada um o caminho de destino do plano e os caminhos dos documentos já escritos, para que ele linke em vez de repetir.
   Documentos sem dependência entre si (por exemplo CONTRIBUTING e CHANGELOG) podem ser escritos em paralelo.
4. Ao final, apresente uma tabela com documento, arquivo gerado e pendências `[A CONFIRMAR]` consolidadas, agrupadas por pergunta para o usuário.

Não faça commit nem push dos documentos sem pedido explícito.
