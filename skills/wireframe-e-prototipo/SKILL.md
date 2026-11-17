---
name: wireframe-e-prototipo
description: Use ao transformar requisitos ou histórias em telas (arquitetura de informação, fluxo de telas, rabiscoframe, wireframe, protótipo navegável em HTML/CSS ou React), escolher a fidelidade certa, priorizar o escopo do MVP ou preparar o handoff de design para desenvolvimento. Baseado em Introdução e boas práticas em UX Design e UX e Usabilidade (Caelum).
---

# Do requisito à tela: wireframe e protótipo

A pergunta que guia a fidelidade é: **o que preciso aprender com isto?** Fluxo e estrutura se validam com rabisco; conteúdo e hierarquia com wireframe; interação e sensação com protótipo. Fidelidade alta cedo demais faz as pessoas discutirem a cor do botão em vez do problema.

## Sequência

1. **Objetivo e restrições**: problema, persona, tarefa principal, métricas de sucesso, plataforma.
2. **Priorize o escopo** pela estratégia do cupcake: cada versão é pequena mas **completa** (bolinho inteiro), não uma camada de bolo gigante sem cobertura. Classifique funcionalidades por valor para o usuário × esforço; o que não entra agora vai para o backlog com o motivo. Um produto nunca está pronto.
3. **Arquitetura de informação**: inventário de conteúdo, agrupamento (card sorting), nomes da navegação, mapa do site. Regra prática: o caminho até o que importa deve ser curto e previsível (a "regra dos 3 cliques" é um lembrete, não uma lei: cliques claros valem mais que poucos).
4. **Fluxo de telas**: caminho feliz, alternativas e erros. Desenhe primeiro o fluxo, depois as telas.
5. **Rabiscoframe** (papel ou quadro): várias alternativas rápidas por tela, em equipe (ex.: 8 ideias em 8 minutos). Barato de jogar fora.
6. **Wireframe** (baixa/média fidelidade, em tons de cinza): estrutura, hierarquia, conteúdo real ou realista, sem cor de marca. Anote comportamentos.
7. **Protótipo** (navegável): para testar interação com pessoas reais. Pode ser em Figma ou **direto no código**.
8. **Teste** com 5 usuários; itere.
9. **Handoff** para desenvolvimento.

## Wireframe: como ler e anotar

- Use **conteúdo real** ou realista: "Lorem ipsum" esconde problemas de texto longo e de hierarquia.
- Anotações numeradas para comportamento (o que acontece ao clicar, regra de exibição, origem do dado, estados).
- Desenhe pelo menos: estado padrão, vazio, carregando, erro, e a versão mobile.

## Protótipo em código (preferido quando o time é de devs)

Um protótipo em HTML/CSS ou React com os tokens do projeto testa a interação real e vira o ponto de partida da implementação.

- Estrutura: `prototipos/<fluxo>/index.html` (ou rota `/_prototipos` no app) isolada do código de produção.
- Dados falsos tipados em TypeScript (`fixtures.ts`), cobrindo casos extremos.
- Estados forçáveis por query string (`?estado=vazio`) para testar e revisar rápido.
- Sem back-end real; simule latência (`await esperar(800)`) para ver os estados de carregamento.
- Marque claramente como protótipo; não promova para produção sem revisão de código, acessibilidade e testes.

## Wireframe × protótipo × mockup

| Artefato | Responde | Custo | Quando |
|---|---|---|---|
| Rabiscoframe | Qual estrutura e fluxo? | Minutos | Exploração, alinhamento rápido |
| Wireframe | O que vai onde, em que ordem? | Horas | Definir hierarquia e conteúdo |
| Mockup | Como vai parecer? | Horas a dias | Validar identidade visual |
| Protótipo | Como vai funcionar? | Dias | Testar com usuários, convencer stakeholders |

## Handoff (especificação do design)

Para cada tela/componente entregue:

- Link do arquivo ou do protótipo e a versão.
- Tokens usados (nunca valores soltos); componentes do design system reutilizados e novos.
- Todos os estados e variantes; comportamento responsivo por breakpoint.
- Microinterações (gatilho, regras, feedback, laços) e tempos.
- Microtextos finais, incluindo erros e vazios.
- Acessibilidade: ordem de foco, nomes acessíveis, papéis, atalhos.
- Critérios de aceite verificáveis (ligados às histórias).

## Checklist

- [ ] Fidelidade escolhida pelo que se quer aprender.
- [ ] Escopo priorizado; versão pequena mas completa.
- [ ] Fluxo com caminho feliz, alternativas e erros.
- [ ] Conteúdo realista e estados desenhados.
- [ ] Testado com usuários antes de virar especificação.
- [ ] Handoff com tokens, estados, responsivo, textos e acessibilidade.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 2 (métodos e entregáveis de UX), 3 (wireframes, protótipos e rabiscoframes) e 12 (priorização e estratégia dos cupcakes).
- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 7 (dos requisitos ao design, rabiscoframe e wireframe em time), 8.6–8.7 (protótipos e prototipagem em papel) e 10.2 (especificação do design).
- *SEO Prático* (Casa do Código). Cap. 7 (estrutura e organização do site, URLs).
- *Sprint* (Jake Knapp). Protótipo de fachada em um dia.

Skills relacionadas: `pesquisa-com-usuario`, `design-system-tokens`, `componentes-de-interface`.
