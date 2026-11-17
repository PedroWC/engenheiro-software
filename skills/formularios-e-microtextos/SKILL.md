---
name: formularios-e-microtextos
description: Use ao desenhar, implementar ou revisar formulários (cadastro, checkout, login, filtros) e os textos da interface (rótulos, botões, mensagens de erro, estados vazios, confirmações, tom de voz). Baseado em Introdução e boas práticas em UX Design, HTML5 e CSS3, A Web Mobile e UX e Usabilidade (Caelum).
---

# Formulários e microtextos

Formulário é onde o usuário trabalha para o sistema. Cada campo a mais custa conversão; cada mensagem confusa custa uma ligação para o suporte. Microtexto é o texto pequeno que decide se a pessoa entende o que fazer.

## Formulários

### Menos campos
1. Para cada campo, pergunte: **precisamos disso agora?** O que pode ser pedido depois, inferido (cidade pelo CEP) ou buscado (endereço pela API) sai do formulário.
2. Seja honesto: diga por que pede um dado sensível ("Usamos o celular só para avisar da entrega").
3. Faça o trabalho pesado pelo usuário: formate CPF e telefone enquanto digita, aceite com e sem pontuação, sugira datas.

### Estrutura
- **Uma coluna**, rótulo **acima** do campo, ordem lógica do mundo real.
- Agrupe por assunto com `fieldset`/`legend` e títulos; formulários longos em etapas com indicador de progresso e possibilidade de voltar sem perder dados.
- Marque os opcionais ("(opcional)") em vez de encher de asteriscos os obrigatórios, se a maioria for obrigatória.
- Largura do campo sugere o tamanho da resposta (CEP curto, endereço longo).
- Um botão primário por formulário, com verbo e objeto, alinhado ao fluxo de leitura. Não use botão "Limpar".

### Tipos e ajudas nativas
- `type="email|tel|url|number|date|search"`, `inputmode`, `autocomplete`, `enterkeyhint`: teclado certo no celular e preenchimento automático.
- `autofocus` só no primeiro campo de telas cujo único objetivo é o formulário.
- **Placeholder não é rótulo** e não deve ter informação essencial: ele some quando a pessoa digita.
- Texto de ajuda visível abaixo do campo, ligado por `aria-describedby`.

### Validação
- Valide **ao sair do campo** (blur) e no envio; não grite enquanto a pessoa ainda está digitando. Depois do primeiro erro, revalide enquanto digita para mostrar a correção.
- Mensagem perto do campo, com ícone e texto (não só borda vermelha), e resumo no topo em formulários longos, com foco no primeiro erro.
- O servidor sempre valida também. Com TypeScript, compartilhe o schema (Zod/Valibot) entre front e back.
- Desabilite o botão **durante** o envio (com estado de carregamento), não antes: botão desabilitado sem explicação é um beco sem saída.
- Preserve o que foi digitado em qualquer erro.

## Microtextos

### Princípios
- **Fale a língua do usuário**: "Seu pedido" e não "Registro de transação"; nada de códigos (`ERR_422`) na tela.
- **Benefícios, não funcionalidades**: "Receba o boleto no e-mail" em vez de "Ativar notificação por e-mail".
- **Curto**: corte metade, depois corte de novo. Frase na ordem direta, voz ativa.
- **Consistente**: o mesmo nome para a mesma coisa em toda a interface (mantenha um glossário; o agente `doc-regras-negocio-glossario` ajuda a criá-lo).
- Formatos `pt-BR`: `Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' })`, datas `dd/mm/aaaa`, separador decimal vírgula.

### Padrões por tipo

| Tipo | Faça | Evite |
|---|---|---|
| Botão | "Salvar pedido", "Enviar proposta" | "OK", "Sim", "Clique aqui" |
| Erro de campo | "Informe um CEP com 8 números" | "Campo inválido" |
| Erro de sistema | "Não conseguimos salvar agora. Seus dados estão guardados; tente de novo em alguns segundos." | "Erro 500" ou culpar a pessoa |
| Estado vazio | Explica o que aparece ali e oferece a primeira ação ("Nenhum pedido ainda. Criar pedido") | Tela em branco |
| Confirmação destrutiva | Diz a consequência e o objeto: "Excluir 3 clientes? Isso não pode ser desfeito." Botão "Excluir clientes" | "Tem certeza?" com "Sim/Não" |
| Sucesso | Diz o que aconteceu e o próximo passo | Só um "Sucesso!" |
| Carregamento longo | Diz o que está acontecendo e quanto falta | Spinner infinito |

### Tom de voz
Defina 3 ou 4 atributos (ex.: claro, próximo, sem gírias) e o que cada um **não** é. Em erros e situações de dinheiro ou saúde, o tom fica neutro e direto; humor só em momentos leves. A personalidade da marca aparece nos detalhes, não em atrapalhar a tarefa.

## Checklist

- [ ] Cada campo justificado; nenhum que possa ser inferido.
- [ ] Rótulo visível e ligado; `type`, `inputmode` e `autocomplete` corretos.
- [ ] Validação no blur e no envio, mensagem que diz como corrigir, dados preservados.
- [ ] Botões com verbo + objeto; confirmações dizem a consequência.
- [ ] Estados vazio, erro, carregando e sucesso escritos.
- [ ] Formatos brasileiros com `Intl`.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 4.6–4.7 (prevenir erros, simplificar formulários), 5.5–5.7 (adivinhar a intenção, fazer o trabalho pesado, ser honesto com os pedidos) e 6 (microtextos).
- *HTML5 e CSS3* (Casa do Código). Cap. 7 (formulários HTML5, mensagens de ajuda e erro, autofocus, placeholder, botões).
- *A Web Mobile* (Casa do Código). Cap. 24–26 (input types semânticos e usabilidade de formulários mobile).
- *UX e Usabilidade Aplicados em Mobile e Web* (Caelum). Cap. 8.1 (prevenção e recuperação de erros).

Skills relacionadas: `acessibilidade-web`, `componentes-de-interface`, `heuristicas-de-usabilidade`.
