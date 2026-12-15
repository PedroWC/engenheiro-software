---
name: refatoracao
description: Use ao refatorar código existente, identificar maus cheiros (code smells) ou planejar uma sequência segura de pequenas transformações sem mudar o comportamento. Baseado em Fowler (Refatoração, 2ª ed.) e Feathers (Código Legado).
---

# Refatoração

Refatorar é mudar a estrutura interna do código **sem mudar o comportamento observável**, em passos pequenos, cada um mantendo os testes verdes. Esta skill condensa os princípios do catálogo de Fowler e as técnicas de Feathers para código sem testes. Não substitui a leitura dos livros: consulte o capítulo indicado quando precisar da mecânica completa de uma refatoração.

## Quando usar

- O pedido é "limpar", "melhorar", "reorganizar" ou "preparar para uma nova funcionalidade" sem mudar o que o código faz.
- Uma revisão de código (skill `revisao-de-codigo`) apontou maus cheiros.
- Uma funcionalidade nova está difícil de encaixar: "primeiro torne a mudança fácil, depois faça a mudança fácil" (Fowler, cap. 2, "Quando devemos refatorar?").

## Regras inegociáveis

1. **Dois chapéus** (Fowler, cap. 2): ou você adiciona funcionalidade, ou refatora. Nunca os dois no mesmo passo nem no mesmo commit.
2. **Rede de segurança antes de mexer**: sem testes cobrindo o trecho, escreva testes de caracterização primeiro (Feathers, cap. 13). Se não der para testar, quebre dependências com as técnicas de Feathers (cap. 25) antes.
3. **Passos pequenos**: cada passo compila, roda os testes e pode virar commit. Se um passo quebrar algo, desfaça em vez de depurar.
4. **Desempenho depois**: refatore para clareza, meça, e só então otimize o ponto quente medido (Fowler, cap. 2, "Refatoração e desempenho").
5. **Nomes primeiro**: um bom nome é a refatoração mais barata e muitas vezes a mais valiosa.

## Processo

1. Delimite o escopo: quais arquivos/funções, e qual comportamento deve ser preservado.
2. Verifique a cobertura de testes do escopo. Se faltar, escreva testes de caracterização (assertam o comportamento atual, mesmo que estranho).
3. Liste os maus cheiros encontrados (tabela abaixo) e escolha a refatoração correspondente.
4. Planeje uma sequência de passos pequenos; apresente o plano ao usuário antes de mudanças grandes.
5. Execute passo a passo, rodando os testes a cada passo. Sugira um commit por passo coerente.
6. Ao final, confirme que nenhum teste mudou de expectativa (só de estrutura).

## Maus cheiros → refatorações (Fowler, cap. 3)

| Mau cheiro | Sinal | Refatorações típicas (caps. 6 a 12) |
|---|---|---|
| Nome misterioso | Precisa ler o corpo para entender o nome | Renomear variável/campo, Mudar declaração de função |
| Código duplicado | Mesma lógica em dois lugares | Extrair função, Deslocar instruções, Subir método |
| Função longa | Precisa de comentários para separar blocos | Extrair função, Substituir temp por consulta, Decompor condicional |
| Lista longa de parâmetros | 4+ parâmetros, flags booleanas | Introduzir objeto de parâmetros, Preservar objeto inteiro, Remover argumento de flag |
| Dados globais / mutáveis | Estado alterado de qualquer lugar | Encapsular variável, Separar variável, Separar consulta de modificador |
| Alteração divergente | Um módulo muda por vários motivos | Separar em fases, Extrair classe, Mover função |
| Cirurgia com rifle | Uma mudança toca muitos módulos | Mover função/campo, Combinar funções em classe, Internalizar classe |
| Inveja de recursos | Função usa mais dados de outro objeto que do seu | Mover função, Extrair função |
| Agrupamentos de dados | Os mesmos campos andam juntos | Extrair classe, Introduzir objeto de parâmetros |
| Obsessão por primitivos | `string` para CPF, `number` para dinheiro | Substituir primitivo por objeto (Value Object), Substituir código de tipo por subclasses |
| Switches repetidos | O mesmo `switch`/`if` por tipo em vários lugares | Substituir condicional por polimorfismo (ou Strategy, GoF) |
| Laços | Laço que filtra/transforma/acumula | Substituir laço por pipeline (`filter`/`map`/`reduce`), Dividir laço |
| Generalidade especulativa | Abstrações "para o futuro" sem uso | Internalizar função/classe, Remover código morto |
| Cadeias de mensagens | `a.b().c().d()` | Ocultar delegação, Extrair função |
| Intermediário | Classe que só repassa chamadas | Remover intermediário, Internalizar função |
| Classe grande | Muitos campos e responsabilidades | Extrair classe, Extrair subclasse, Substituir primitivo por objeto |
| Classe de dados | Só getters/setters, lógica fica fora | Mover função para a classe, Encapsular registro |
| Herança recusada | Subclasse ignora o que herda | Substituir subclasse por delegação, Substituir superclasse por delegação |
| Comentários | Comentário explicando o *quê* | Extrair função com nome que diga o quê; mantenha comentários de *por quê* |

## Particularidades para TypeScript (Node/Bun)

- Use o compilador como rede extra: ative `strict` e rode `tsc --noEmit` a cada passo.
- "Substituir primitivo por objeto" em TS: prefira uma classe com construtor privado e fábrica que valida (`Cpf.criar(valor)`), ou um tipo "branded" quando só a checagem de tipo for necessária.
- "Substituir condicional por polimorfismo": uma `interface` + classes, ou um mapa `Record<Tipo, Estrategia>` quando o comportamento for pequeno.
- Prefira refatorações automáticas do editor (renomear, extrair, mover) às manuais.
- Em código com Oracle, mantenha SQL e mapeamento em repositórios ao extrair; não espalhe consultas durante a refatoração (ver skill `modelagem-oracle`).

## Código legado sem testes (Feathers)

- **Algoritmo de mudança** (Feathers, cap. 2): identifique pontos de mudança, encontre pontos de teste, quebre dependências, escreva testes, faça a mudança e refatore.
- **Seams (costuras)** (cap. 4): lugares onde dá para alterar o comportamento sem editar ali, por exemplo injetar uma dependência pelo construtor em vez de instanciá-la dentro.
- **Brotar método / brotar classe** (cap. 6): quando não dá para testar o código antigo, escreva o código novo testado ao lado e chame-o do antigo.
- **Envolver método / envolver classe** (cap. 6): adicione comportamento antes/depois sem tocar no corpo original (aproxima-se do Decorator, GoF).
- **Testes de caracterização** (cap. 13): registre o que o código faz hoje antes de decidir o que ele deveria fazer.

## Saída esperada

Ao propor uma refatoração, entregue:
1. Os maus cheiros encontrados, com arquivo e linha.
2. A sequência de passos, cada um com o nome da refatoração do catálogo.
3. O estado dos testes antes e depois de cada passo.
4. O que ficou fora de escopo (mudanças de comportamento viram outra tarefa).

## Fontes

Consulte o capítulo citado para a mecânica completa e os exemplos. Os resumos acima são paráfrases; os livros têm direitos autorais e não devem ser copiados.

- Martin Fowler, *Refatoração: Aperfeiçoando o Design de Códigos Existentes*, 2ª ed. (Novatec, 2019). Cap. 2 (princípios), cap. 3 (maus cheiros), cap. 4 (testes), caps. 6 a 12 (catálogo).
- Michael C. Feathers, *Trabalho Eficaz com Código Legado* (PDF escaneado; a busca por texto não funciona sem OCR).
- Robert C. Martin, *Código Limpo* (escaneado). Nomes, funções e comentários.
- Erich Gamma et al., *Padrões de Projetos* (GoF). Destinos de refatoração como Strategy, State, Decorator.

Skills relacionadas: `revisao-de-codigo`, `tdd`, `arquitetura-ddd`, agente `mapeador-de-divida-tecnica`.
