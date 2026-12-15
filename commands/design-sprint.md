---
description: Conduz um design sprint de cinco etapas (mapear, esboçar, decidir, prototipar, testar) encadeando os agentes analista-de-produto, pesquisador-ux e designer-de-interface, para validar uma ideia com usuários antes de construir.
argument-hint: "[etapa: mapear|esbocar|decidir|prototipar|testar] <desafio ou ideia de produto>"
---

Conduza um design sprint sobre o desafio em `$ARGUMENTS`. O objetivo é sair com uma resposta de usuários reais a uma pergunta de negócio, não com código de produção.

Se a primeira palavra de `$ARGUMENTS` for uma etapa, comece por ela e leia o que já existe em `docs/sprint/`. Caso contrário, comece pela etapa 1. Guarde tudo em `docs/sprint/<AAAA-MM-DD>-<tema>/`, um arquivo por etapa.

1. **Mapear (agente `analista-de-produto`).**
   - Meta de longo prazo e as perguntas do sprint, escritas como "Será que...?" (o que pode dar errado).
   - Mapa da jornada em Mermaid: atores à esquerda, objetivo à direita, 5 a 15 passos.
   - Perguntas aos especialistas (negócio, suporte, técnica) e anotações "Como poderíamos...?".
   - O **alvo**: um cliente e um momento da jornada para o sprint focar.
   Mostre o mapa e o alvo e **espere a confirmação** antes de seguir.

2. **Esboçar (agente `designer-de-interface`, só a direção, sem implementar).**
   - Referências de soluções existentes (de outros mercados também) e o que aproveitar de cada uma.
   - De 2 a 4 soluções concorrentes para o alvo, cada uma como esboço em três quadros (wireframe em texto ou Mermaid) com título.

3. **Decidir.**
   - Compare as soluções contra a meta e as perguntas "Será que...?" numa tabela.
   - Recomende uma (ou uma combinação) e diga o que se perde com a escolha. **A decisão é do usuário**: apresente e espere.
   - Monte o storyboard de 5 a 15 quadros, do ponto de entrada do usuário até o fim do teste.

4. **Prototipar (agente `designer-de-interface`).**
   - Protótipo descartável, só com a fachada necessária para o teste: HTML/CSS estático ou navegável, dados falsos realistas, nada de back-end.
   - Em pasta separada (`prototipo/` dentro do diretório do sprint), fora do código de produção.
   - Lista do que é falso no protótipo, para não ser confundido com o produto.

5. **Testar (agente `pesquisador-ux`).**
   - Critérios de recrutamento para 5 entrevistados do perfil do alvo.
   - Roteiro de entrevista em cinco partes: boas-vindas, contexto, apresentação do protótipo, tarefas, conclusão.
   - Grade de observação (entrevistado × pergunta do sprint) para anotar padrões.
   - Depois das entrevistas, se o usuário trouxer as anotações: síntese com padrões vistos em 3 ou mais pessoas e a resposta a cada "Será que...?".

Ao final, apresente: o que cada agente produziu, os arquivos criados, as perguntas respondidas e as que continuam abertas, e o próximo passo (construir, iterar o protótipo ou abandonar a ideia). Pendências `[A CONFIRMAR]` viram perguntas para o usuário.

O roteiro de cinco dias pode ser comprimido; diga quanto tempo cada etapa costuma levar com o time real. Não faça commit, push nem instale dependências sem pedido explícito.

Base: *Sprint* (Jake Knapp), *Direto ao Ponto* (Casa do Código) e *A Startup Enxuta* (Eric Ries). Resuma com palavras próprias; não copie trechos.
