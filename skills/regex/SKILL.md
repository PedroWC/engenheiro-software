---
name: regex
description: Use ao escrever, explicar, depurar ou revisar uma expressão regular (validação, extração, busca e substituição, grep/sed, JavaScript ou Oracle REGEXP_*), ou ao decidir se regex é a ferramenta certa. Baseado em Expressões Regulares: uma abordagem divertida (Aurelio Marinho Jargas).
---

# Expressões regulares

Regex é ótima para padrões de texto regulares e péssima para estruturas aninhadas. Escreva a mais simples que resolve, explique cada parte e prove com casos que devem casar e casos que não devem.

## Quando usar

- Validar formato (CEP, placa, código interno), extrair campos de logs, buscar e substituir em massa.
- Explicar uma regex herdada que ninguém entende.
- Usar regex no Oracle (`REGEXP_LIKE`, `REGEXP_SUBSTR`, `REGEXP_REPLACE`, `REGEXP_COUNT`) ou em ferramentas (`grep -E`, `rg`, `sed -E`).

**Não use regex** para HTML/XML/JSON (use um parser), para validar e-mail ou URL a fundo (use `URL`, uma lib ou o schema), nem para regras com cálculo (CPF/CNPJ têm dígito verificador: valide formato com regex e o dígito com código).

## Metacaracteres essenciais

| Tipo | Símbolos | Significado |
|---|---|---|
| Representantes | `.` `[...]` `[^...]` | qualquer caractere, lista, lista negada |
| Classes | `\d` `\w` `\s` (e `\D` `\W` `\S`) | dígito, palavra, espaço (e negações) |
| Quantificadores | `?` `*` `+` `{n,m}` | opcional, zero ou mais, um ou mais, intervalo |
| Não gulosos | `*?` `+?` `??` | casam o mínimo possível |
| Âncoras | `^` `$` `\b` | início, fim, borda de palavra |
| Grupos | `(...)` `(?:...)` `(?<nome>...)` | captura, sem captura, captura nomeada |
| Alternância | `\|` | ou |
| Retrovisor | `\1` `\k<nome>` | repete o que o grupo casou |
| Lookaround | `(?=...)` `(?!...)` `(?<=...)` `(?<!...)` | olha à frente/atrás sem consumir |

## Regras

1. **Ancore validações** com `^...$`; sem âncora, `\d{5}` casa dentro de `abc123456`.
2. **Seja específico**: troque `.*` por uma lista negada (`[^"]*` em vez de `.*` entre aspas). É mais correto e mais rápido.
3. **Evite retrocesso catastrófico (ReDoS)**: quantificadores aninhados sobre o mesmo conteúdo, como `(a+)+`, `(\w+\s?)*`, podem travar o processo com uma entrada maliciosa. Nunca aplique regex de usuário sem limite; limite o tamanho da entrada antes.
4. **Prefira grupos sem captura** `(?:...)` quando não precisa do valor, e **grupos nomeados** quando precisa.
5. **Escape** o que é literal (`\.` `\(` `\$`); para montar regex a partir de texto do usuário, escape todos os metacaracteres.
6. **Documente** regex longas: quebre em partes nomeadas no código, com um comentário por parte.
7. **Teste** com uma tabela de casos positivos e negativos (inclua vazio, espaços nas bordas, acentos, quebra de linha).

## Em JavaScript/TypeScript

- Flags: `g` (todas), `i` (sem caixa), `m` (`^`/`$` por linha), `s` (`.` casa quebra de linha), `u` (Unicode, use sempre com texto em português), `v` (conjuntos Unicode, Node 20+), `y` (aderente), `d` (índices).
- `str.matchAll(re)` exige `g`; `re.test` com `g` guarda `lastIndex` entre chamadas, cuidado ao reutilizar a mesma instância.
- Acentos: `\w` não casa `ç` nem `ã`; use `\p{L}` com a flag `u`.
- Substituição com grupos nomeados: `texto.replace(/(?<d>\d{2})\/(?<m>\d{2})/u, "$<m>/$<d>")`.

```ts
const CEP = /^(?<prefixo>\d{5})-?(?<sufixo>\d{3})$/u;
const m = CEP.exec(entrada.trim());
if (!m?.groups) throw new ErroDeValidacao("CEP inválido");
```

## No Oracle

- Sintaxe POSIX estendida: não há `\d` em versões antigas (use `[[:digit:]]`), não há lookaround nem quantificador não guloso em todas as funções; confira na versão do banco.
- `REGEXP_LIKE(col, '^[0-9]{5}-?[0-9]{3}$')` em `CHECK` constraints para validar formato no banco.
- Regex em `WHERE` não usa índice comum: em tabela grande, filtre antes por outra coluna ou use um índice baseado em função.

## Saída esperada

A regex, a explicação parte por parte, a tabela de casos que casam e não casam, as flags usadas, e um alerta se houver risco de ReDoS ou se um parser seria melhor.

## Fontes

Resumos com palavras próprias. A obra tem direitos autorais e não deve ser copiada.

- Aurelio Marinho Jargas, *Expressões Regulares: uma abordagem divertida* (Novatec). Metacaracteres por tipo (representantes, quantificadores, âncoras, outros), a diferença entre os dialetos de cada linguagem e ferramenta, e dicas para escrever expressões legíveis e eficientes.

Skills relacionadas: `typescript-node`, `modelagem-oracle`.
