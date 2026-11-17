---
description: Fluxo de UI/UX de ponta a ponta. Escolhe e encadeia os agentes de design (pesquisa, criação de tela, design system, revisão de usabilidade e de acessibilidade) a partir do pedido.
argument-hint: "[criar|revisar|acessibilidade|design-system|pesquisar] <tela, fluxo, caminho ou ideia>"
---

Conduza o trabalho de UI/UX pedido em `$ARGUMENTS`.

1. **Identifique o modo** pela primeira palavra de `$ARGUMENTS` ou, se não houver, pelo pedido:
   - `criar` (ou "crie/desenhe/prototipe a tela..."): agente `designer-de-interface`.
   - `revisar` ("essa tela está boa?", "o fluxo está confuso"): agente `revisor-ux` se estiver disponível; senão, aplique a skill `heuristicas-de-usabilidade`. Em seguida, `revisor-acessibilidade`.
   - `acessibilidade` ("WCAG", "leitor de tela"): agente `revisor-acessibilidade`.
   - `design-system` ("inconsistente", "tokens", "padronizar"): agente `curador-design-system`.
   - `pesquisar` ("validar ideia", "testar com usuários", "personas"): agente `pesquisador-ux`.
   Se o modo for ambíguo, diga qual escolheu e por quê em uma linha, e siga.

2. **Modo `criar`, encadeado:**
   1. Se não houver persona nem objetivo claros, peça ao `pesquisador-ux` uma proto-persona e as tarefas principais (marcadas como hipótese).
   2. Se o projeto não tiver tokens e tiver CSS existente, rode o `curador-design-system` só na etapa de inventário e proposta, para o design nascer consistente.
   3. Acione o `designer-de-interface`. Mostre a **direção de design** (fluxo, hierarquia, wireframe, tokens) e **espere a aprovação** antes da implementação, exceto em ajustes pequenos.
   4. Depois da implementação, rode `revisor-acessibilidade` e a revisão heurística em paralelo, e devolva os achados graves ao `designer-de-interface` para corrigir.
   5. Termine com o plano de teste rápido com 5 usuários (`pesquisador-ux`).

3. **Modo `design-system`:** mostre o inventário e a proposta de tokens e espere a aprovação antes de gerar arquivos e migrar; a migração vai em lotes pequenos.

4. **Ao final**, apresente: o que foi feito por cada agente, arquivos criados ou alterados, achados por gravidade, pendências `[A CONFIRMAR]` agrupadas como perguntas para o usuário e o próximo passo sugerido.

Não faça commit, push nem instale dependências sem pedido explícito.
