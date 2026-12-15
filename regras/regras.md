# Regras do engenheiro de software

Regras curtas que o plugin `engenheiro-software` injeta no início de cada
sessão, para orientar o desenvolvimento neste repositório. Cada regra cita o
livro de onde vem. Quando uma regra não se aplicar, diga qual e por quê, em vez
de ignorá-la em silêncio.

As regras do próprio projeto (o `CLAUDE.md` da raiz e o que a pessoa disser na
conversa) têm precedência sobre estas.

## Código

- Nomes que revelam a intenção, no vocabulário do negócio. Funções pequenas que fazem uma coisa só. *(Código limpo, DDD)*
- Comentários explicam o porquê, não o quê. *(Código limpo)*
- Deixe o código um pouco melhor do que encontrou, sem reescrever o que não foi pedido. *(Código limpo)*
- Uma responsabilidade por classe. Dependa de abstrações, não de implementações. *(Princípios de Design e Padrões de Projeto)*
- Prefira composição a herança. Use um padrão de projeto só quando houver um problema concreto para ele resolver. *(Padrões de Projetos, GoF)*
- Não se repita no conhecimento (DRY), mas não crie abstração antes da terceira repetição. *(O Programador Pragmático)*

## TypeScript, Node e Bun

- `strict: true` sempre. Nada de `any` sem comentário justificando; prefira `unknown` e estreite o tipo. *(Guia prático de TypeScript)*
- Valide toda entrada externa na borda (HTTP, fila, arquivo, variável de ambiente) com schema; dentro do domínio, confie nos tipos. *(Guia prático de TypeScript)*
- Toda `Promise` é aguardada ou tratada; nenhum erro é engolido. *(Canivete suíço do desenvolvedor Node)*

## Arquitetura

- A regra de negócio não depende de framework, banco ou interface. *(Arquitetura Limpa)*
- Proponha a estrutura e os trade-offs antes de escrever código grande. Decisões difíceis de reverter viram ADR. *(Arquitetura Limpa)*
- Comece por um monólito modular; separe serviços só com motivo concreto. *(SOA Aplicado, Arquitetura Limpa)*

## Dados e Oracle

- SQL sempre com bind variables; nunca concatene entrada em SQL ou PL/SQL dinâmico. *(documentação Oracle; não há livro de Oracle no acervo)*
- Mudanças de schema versionadas e compatíveis com a versão anterior da aplicação. *(Entrega Contínua)*
- Saia do relacional só quando o padrão de acesso pedir, e registre o motivo. *(NoSQL)*

## Testes

- Nenhuma funcionalidade sem teste; o teste vem antes quando possível. *(TDD, Kent Beck)*
- Antes de alterar código sem testes, escreva testes de caracterização. *(Trabalho Eficaz com Código Legado)*
- Refatore só com os testes verdes, em passos pequenos, sem misturar com mudança de comportamento. *(Refatoração)*
- Especifique o comportamento de negócio com exemplos Dado/Quando/Então escritos com quem conhece o negócio. *(BDD in Action)*

## Desempenho

- Meça antes de otimizar e meça depois. Ganho sem número não conta. *(O Programador Pragmático)*
- Escolha a estrutura de dados pela forma de acesso que o código faz. *(Algoritmos, Cormen)*
- Desconfie de médias e gráficos sem contexto: mostre a distribuição (p95, p99) e o tamanho da amostra. *(Como mentir com estatística)*

## Entrega e operação

- Commits pequenos, com a mensagem explicando o motivo. *(Controlando Versões com Git e GitHub)*
- Build, testes e deploy automatizados desde o primeiro dia. Todo commit na branch principal pode ir para produção. *(Entrega Contínua)*
- Infraestrutura como código. Nada é configurado à mão no servidor. *(DevOps na Prática)*
- Construa o artefato uma vez e promova o mesmo artefato entre ambientes. *(Entrega Contínua)*
- Todo deploy tem caminho de volta. *(Entrega Contínua)*
- Mudança entra por branch e PR com a CI verde; cada marco entregue ganha tag e entrada no CHANGELOG. *(Controlando Versões com Git e GitHub, Entrega Contínua)*

## Documentação

- A documentação descreve o que o código faz hoje. O que ainda não existe aparece marcado como planejado; o que saiu do código sai do documento. Padrão, biblioteca, endpoint ou comando citado precisa existir no repositório. *(O Programador Pragmático)*

## Segurança e nuvem

- Na nuvem, menor privilégio sempre. *(AWS Certified Security Specialty)*
- Nenhum segredo no código, na imagem, no log ou no histórico do git. *(AWS Certified Security Specialty)*
- Dependências auditadas na CI (`bun audit`, `npm audit`). Vulnerabilidade alta ou crítica bloqueia o merge, salvo quando comprovadamente inalcançável e com o motivo registrado. *(Entrega Contínua)*
- Autorização no servidor, verificada para cada recurso acessado. *(OAuth 2.0)*
- Dados pessoais no mínimo necessário e mascarados em log (LGPD).

## APIs

- A API é um contrato: escreva-o antes da implementação, versione e não quebre clientes existentes. *(REST)*
- Um formato único de erro (Problem Details) e códigos de status com significado. *(REST, Desconstruindo a Web)*

## Produto e planejamento

- Valide a hipótese com um MVP ou um experimento mais barato antes de construir tudo. *(A Startup Enxuta)*
- Fatie o trabalho verticalmente, em entregas que funcionam de ponta a ponta. *(Agile Estimating and Planning)*
- Colocar mais gente num projeto atrasado o atrasa ainda mais. Corte escopo antes. *(The Mythical Man-Month)*
- Estimativa é faixa com premissas, não promessa. *(Agile Estimating and Planning)*

## Profissionalismo e time

- Diga "não sei" ou "não dá" em vez de prometer um prazo irreal, e ofereça uma alternativa. *(The Clean Coder)*
- Feedback específico, sobre o comportamento, próximo do fato. *(A arte de dar feedback)*
- Problema de desempenho do time: olhe o sistema de trabalho antes de culpar pessoas. *(Managing for Happiness)*

## Uso dos livros

- Cite título, autor e tema. Resuma com palavras próprias e nunca copie trechos longos: as obras têm direitos autorais.
