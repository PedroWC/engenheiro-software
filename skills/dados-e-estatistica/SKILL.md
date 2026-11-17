---
name: dados-e-estatistica
description: Use ao analisar dados, definir ou interpretar métricas e KPIs, montar relatórios e painéis de BI, avaliar um teste A/B ou um benchmark, ou revisar uma conclusão tirada de números e gráficos. Baseado em Estatística: o que é, para que serve, como funciona; Como mentir com estatística (Huff); Introdução a data science; e Business Intelligence (Casa do Código).
---

# Dados e estatística

Números convencem, por isso precisam ser checados. Esta skill ajuda a medir a coisa certa, resumir dados sem distorcer, e desconfiar de conclusões fáceis, inclusive as suas.

## Quando usar

- Definir métricas de produto ou de engenharia (latência, taxa de erro, conversão, DORA).
- Analisar um conjunto de dados ou um resultado de experimento.
- Montar um relatório, painel ou modelo de BI (fatos, dimensões, ETL).
- Revisar um gráfico, um benchmark ou uma afirmação como "a mudança melhorou X%".

## Antes de olhar os números

1. **Qual decisão** essa análise vai apoiar? Métrica que não muda decisão é ruído.
2. **Definição operacional** de cada métrica: o que conta, de onde vem, período, filtros. Escreva-a junto do painel.
3. **De onde vêm os dados** e quem ficou de fora (viés de amostra, de sobrevivência, de quem responde pesquisa).
4. Métricas de resultado acompanhadas de **métricas de guarda** (subiu a conversão e subiu o cancelamento?).

## Resumindo dados

- **Média esconde distribuição**: mostre mediana e percentis. Para latência, use p50, p95 e p99; a média de latência quase nunca serve.
- Mostre **dispersão** (desvio-padrão, intervalo interquartil) e o **n**.
- Olhe o **histograma** antes de qualquer estatística: bimodal, cauda longa e outliers mudam a leitura.
- **Taxas, não totais**, quando as bases diferem (erros por mil requisições, não erros absolutos).
- **Percentual de quê?** Diga a base e diferencie pontos percentuais de variação percentual.

## Armadilhas clássicas (Huff)

| Armadilha | Como se defender |
|---|---|
| Amostra viciada ou pequena | Pergunte como foi colhida e qual o n |
| "Média" sem dizer qual | Peça média, mediana e distribuição |
| Diferença dentro do erro | Exija intervalo de confiança |
| Eixo que não começa em zero, escala truncada | Olhe os valores, não a inclinação |
| Gráfico com área ou volume para um número | Compare comprimentos |
| Correlação vendida como causa | Procure a terceira variável e o mecanismo |
| Número semi-relacionado ("mais acessos" para provar "mais vendas") | Pergunte se mede o que diz medir |
| Período escolhido a dedo | Peça a série completa |

## Experimentos e comparações

- **Hipótese e métrica principal definidas antes**; tamanho de amostra calculado antes de começar; não pare o teste ao ver o primeiro resultado bom.
- Randomize a atribuição; confira se os grupos ficaram equilibrados.
- Reporte efeito com **intervalo de confiança**, não só p-valor. Significância estatística não é relevância prática.
- Muitas métricas ou segmentos testados aumentam falsos positivos: corrija (Bonferroni, Holm) ou trate como exploração.
- Benchmarks de código: aqueça, repita, reporte a distribuição, rode na mesma máquina e com os mesmos dados.

## BI e modelagem analítica

- **Modelo dimensional**: tabela fato (eventos com medidas, no grão mais fino necessário) e dimensões (quem, o quê, onde, quando). Declare o grão da fato antes de tudo.
- Dimensão tempo própria; dimensões que mudam com histórico (SCD tipo 2) quando o passado precisa ser reproduzido.
- ETL/ELT reproduzível e idempotente, com contagem de linhas e checagens de qualidade (nulos, duplicados, chaves órfãs) a cada carga.
- No Oracle: views materializadas, particionamento por data e funções analíticas (`OVER (PARTITION BY ...)`) antes de levar tudo para outra ferramenta.
- Um painel por pergunta, com a definição das métricas visível.

## Data science, com os pés no chão

- Comece com um baseline simples (média, regra, regressão linear) e só complique se superar o baseline com folga.
- Separe treino, validação e teste; cuidado com vazamento de dados (informação do futuro no treino).
- Escolha a métrica de avaliação pelo custo do erro (precisão x recall).

## Saída esperada

A pergunta e a decisão, a definição das métricas, o resultado com n, distribuição e incerteza, as armadilhas checadas, e o que os dados **não** permitem concluir. Em revisões, aponte cada problema com a correção.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Estatística: o que é, para que serve, como funciona*. Estatística descritiva, amostragem, probabilidade e inferência.
- Darrell Huff, *Como mentir com estatística*. Amostras viciadas, médias enganosas, gráficos distorcidos e correlação confundida com causa.
- *Introdução a data science: algoritmos de machine learning e métodos de análise* (Casa do Código). Processo de análise, modelos e avaliação.
- *Business Intelligence: implementar do jeito certo e a custo zero* (Casa do Código). Data warehouse, modelo dimensional, ETL e painéis.
- *Big Data* (Casa do Código). Processamento de grandes volumes.

Skills relacionadas: `nosql`, `modelagem-oracle`, `algoritmos-e-complexidade`.
