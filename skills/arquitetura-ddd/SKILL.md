---
name: arquitetura-ddd
description: Use ao desenhar ou avaliar a arquitetura de um sistema ou módulo, separar camadas e limites, modelar o domínio com DDD (entidades, objetos de valor, agregados, contextos delimitados) ou escolher padrões de projeto GoF. Baseado em Arquitetura Limpa (Martin), DDD (Evans) e GoF.
---

# Arquitetura e DDD

Boa arquitetura mantém as regras de negócio no centro, independentes de framework, banco de dados e interface, e deixa as decisões sobre esses detalhes adiáveis e reversíveis. O DDD dá a linguagem para modelar esse centro. Esta skill condensa os princípios dos livros; para os argumentos completos, leia os capítulos indicados.

## Quando usar

- Começar um serviço, módulo ou projeto novo e decidir a estrutura de pastas e camadas.
- Avaliar se uma mudança respeita os limites existentes (combine com `revisao-de-codigo`).
- Modelar um domínio de negócio: descobrir entidades, invariantes e fronteiras.
- Escolher um padrão de projeto para um problema concreto de variação ou acoplamento.

## 1. Regra da Dependência (Arquitetura Limpa, caps. 22 e 17)

Dependências de código-fonte apontam **só para dentro**, em direção às políticas de nível mais alto.

```
frameworks / drivers (HTTP, Oracle, filas)  →  adaptadores (controllers, repositórios, presenters)
                                            →  casos de uso (aplicação)
                                            →  entidades (domínio)
```

- O domínio não importa nada de infraestrutura: nem `oracledb`, nem Express/Fastify/Elysia, nem ORM.
- Casos de uso definem as **portas** (interfaces) de que precisam; a infraestrutura as implementa (inversão de dependência, cap. 11).
- Dados que cruzam a fronteira são estruturas simples (DTOs), não entidades nem linhas do banco.
- O banco, a web e os frameworks são detalhes (caps. 30 a 32). O componente Main (cap. 26) monta tudo: é o único lugar que conhece as implementações concretas.
- **Arquitetura gritante** (cap. 21): a estrutura de pastas deve revelar o domínio (`pedidos/`, `faturamento/`), não o framework (`controllers/`, `models/`).

## 2. SOLID e princípios de componentes (Arquitetura Limpa, partes III e IV)

- **SRP**: um módulo responde a um único ator; motivos de mudança diferentes ficam em módulos diferentes (cap. 7).
- **OCP**: estenda comportamento adicionando código, não editando o existente (cap. 8).
- **LSP**: subtipos devem honrar o contrato do tipo base; se a subclasse precisa de `if (this instanceof ...)`, a hierarquia está errada (cap. 9).
- **ISP**: interfaces pequenas e específicas para o cliente (cap. 10).
- **DIP**: dependa de abstrações; detalhes voláteis dependem de políticas estáveis (cap. 11).
- **Componentes**: coesão por REP/CCP/CRP (cap. 13); acoplamento sem ciclos (ADP), dependendo na direção da estabilidade (SDP), com componentes estáveis abstratos (SAP) (cap. 14).
- Prefira composição à herança; use herança quando houver relação "é um" real e o LSP for respeitado (GoF, cap. 1).

## 3. DDD tático: blocos de construção (Evans, Referência, cap. 2)

| Bloco | Use quando | Em TypeScript |
|---|---|---|
| **Entidade** | Identidade importa ao longo do tempo | Classe com `id` imutável; igualdade por id |
| **Objeto de valor** | Só os atributos importam (Dinheiro, Cpf, Periodo) | Classe imutável, validação na fábrica, igualdade por valor |
| **Agregado** | Grupo com invariantes que devem valer juntas | Uma raiz pública; filhos só alterados via raiz; uma transação por agregado |
| **Serviço de domínio** | Operação do domínio que não pertence a uma entidade | Classe sem estado com nome do domínio |
| **Evento de domínio** | Algo relevante aconteceu e outros reagem | Objeto imutável no passado: `PedidoConfirmado` |
| **Repositório** | Obter e guardar agregados | Interface no domínio; implementação Oracle na infraestrutura |
| **Fábrica** | Criação complexa ou com invariantes | Método estático ou classe dedicada |
| **Módulo** | Agrupar conceitos coesos | Pasta/pacote com nome da linguagem onipresente |

Regras práticas para agregados:
- Mantenha-os pequenos; referencie outros agregados **por id**, não por objeto.
- Invariantes dentro do agregado são consistentes na transação; entre agregados, consistência eventual via eventos.
- Evite modelo anêmico: comportamento e invariantes ficam na entidade (`pedido.confirmar()`), não num serviço que manipula setters.

## 4. DDD estratégico (Evans, Referência, caps. 1, 4 e 5)

- **Linguagem onipresente**: os mesmos termos no código, nos testes, nas conversas e nas tabelas.
- **Contexto delimitado**: cada modelo vale dentro de uma fronteira explícita; "Cliente" em Vendas não precisa ser igual a "Cliente" em Cobrança.
- **Mapa de contexto**: documente a relação entre contextos (parceria, cliente/fornecedor, conformista, núcleo compartilhado, serviço de host aberto, linguagem publicada).
- **Camada anticorrupção**: ao integrar com sistemas legados ou externos, traduza o modelo deles para o seu num adaptador; não deixe o modelo externo vazar.
- **Destilação**: identifique o **domínio principal** (onde investir design) e trate subdomínios genéricos com soluções prontas.

## 5. Design flexível (Evans, Referência, cap. 3)

Interfaces reveladoras de intenção, funções sem efeitos colaterais, asserções explícitas de invariantes, classes autônomas e fechamento de operações (`Dinheiro.somar(Dinheiro): Dinheiro`).

## 6. Padrões GoF: quando usar cada um (GoF, caps. 3 a 5)

Use um padrão para resolver uma força concreta, nunca por antecipação (ver "Generalidade especulativa" na skill `refatoracao`).

| Problema | Padrão |
|---|---|
| Variar um algoritmo ou regra em tempo de execução | Strategy |
| Comportamento muda conforme o estado do objeto | State |
| Adicionar responsabilidades sem subclasses | Decorator |
| Integrar interface incompatível (legado, SDK externo) | Adapter (base de uma camada anticorrupção) |
| Simplificar acesso a um subsistema | Facade |
| Criar famílias de objetos sem acoplar a classes concretas | Abstract Factory / Factory Method |
| Montar objeto complexo passo a passo | Builder |
| Notificar interessados de mudanças | Observer (eventos de domínio) |
| Encapsular uma ação como objeto (fila, desfazer, auditoria) | Command |
| Esqueleto de algoritmo com passos variáveis | Template Method (prefira Strategy se a herança incomodar) |
| Tratar parte e todo uniformemente | Composite |
| Cadeia de validações/handlers | Chain of Responsibility |

Evite Singleton global: em Node/Bun, um módulo já é instanciado uma vez; prefira injetar a instância pelo componente Main.

## Estrutura sugerida (TypeScript, Node/Bun)

```
src/
  <contexto>/                 # ex.: pedidos/
    dominio/                  # entidades, objetos de valor, eventos, interfaces de repositório
    aplicacao/                # casos de uso, portas de saída, DTOs
    infraestrutura/           # repositórios Oracle, clientes HTTP, mensageria
    interface/                # controllers HTTP, CLI, consumidores de fila
  main.ts                     # composição: instancia implementações e injeta
```

Verifique a regra da dependência com uma ferramenta (por exemplo `dependency-cruiser` ou regras de import no ESLint) em vez de confiar só na disciplina.

## Saída esperada

Ao propor ou avaliar uma arquitetura, entregue: contextos e seus relacionamentos, agregados com suas invariantes, as portas (interfaces) e quem as implementa, a direção das dependências, e as decisões adiadas (por exemplo "qual fila usar"). Registre decisões importantes como ADRs curtos.

## Fontes

Resumos e paráfrases; consulte os livros para a argumentação completa. As obras têm direitos autorais e não devem ser copiadas.

- Robert C. Martin, *Arquitetura Limpa* (Alta Books). Caps. 7 a 11 (SOLID), 13 e 14 (componentes), 17 (fronteiras), 20 a 22 (regras de negócio, arquitetura gritante, arquitetura limpa), 26 (Main), 30 a 32 (detalhes).
- Eric Evans, *Domain-Driven Design Referência* (resumo dos padrões). Cap. 1 (linguagem e contexto), 2 (blocos de construção), 3 (design flexível), 4 (mapa de contexto), 5 (destilação), 6 (estrutura em larga escala).
- *Domain Driven Design Rápido* (InfoQ, resumo do livro de Evans).
- Erich Gamma et al., *Padrões de Projetos* (GoF). Cap. 1 (composição x herança), 3 (criação), 4 (estruturais), 5 (comportamentais).
- Robert C. Martin, *Princípios de Design e Padrões de Projeto*.
- Paulo Silveira et al., *Introdução à Arquitetura e Design de Software*.

Skills relacionadas: `modelagem-oracle` (persistência de agregados), `refatoracao`, `revisao-de-codigo`, `tdd`.
