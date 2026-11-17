---
name: mobile-android
description: Use ao criar ou revisar um app Android (Activities, ciclo de vida, interface, persistência local, consumo de API REST, permissões, publicação no Google Play), ao montar a entrega contínua de um app (branches, testes, assinatura, distribuição para testadores) ou ao decidir entre app nativo, web responsiva, PWA ou híbrido. Baseado em Google Android, Entrega contínua em Android e A Web Mobile (Casa do Código).
---

# Mobile e Android

Um app mobile roda num aparelho com bateria, rede instável, telas variadas e um sistema operacional que pode matar o processo a qualquer momento. As boas práticas de arquitetura e testes continuam valendo, mas o ciclo de vida, o armazenamento local e a distribuição mudam bastante. Esta skill resume os livros e aponta as ferramentas atuais quando o livro usa uma API antiga.

## Quando usar

- Decidir se o produto precisa de app nativo.
- Criar ou revisar código Android (Kotlin ou Java).
- Montar CI/CD de um app: build, testes, assinatura e distribuição.
- Integrar o app com uma API REST do back-end Node/Bun.

## App ou web? (A Web Mobile, cap. 2 a 4)

| Opção | Bom quando | Custo |
|---|---|---|
| Web responsiva | conteúdo e formulários; alcance máximo | um código, sem loja |
| PWA | uso recorrente, offline simples, instalação sem loja (veja `pwa-e-performance-percebida`) | um código, recursos de hardware limitados |
| Híbrido / multiplataforma (React Native, Flutter, Capacitor) | time web, Android e iOS com o mesmo código | uma base, camada nativa quando precisar |
| Nativo | hardware intenso, desempenho, integração profunda com o sistema | um código por plataforma |

Escolha pela necessidade do usuário e pela capacidade do time, não pela moda. Para quem trabalha com TypeScript, React Native ou Capacitor reaproveitam conhecimento e código de domínio.

## Arquitetura do app (Google Android, cap. 2)

- Entenda o **ciclo de vida** de Activity e Fragment: a tela é recriada na rotação e o processo pode morrer em segundo plano. Estado da tela em `ViewModel`; estado que precisa sobreviver à morte do processo em `SavedStateHandle` ou persistência.
- Camadas separadas: interface (Activity/Fragment ou Compose), apresentação (ViewModel), domínio (casos de uso) e dados (repositórios). A mesma separação da skill `arquitetura-ddd`.
- Trabalho pesado fora da thread principal (coroutines, WorkManager para tarefas que precisam terminar).
- Injeção de dependência (Hilt ou manual) para testar cada camada isolada.

## Interface (Google Android, cap. 3 e 9)

- Layouts que se adaptam a tamanhos e orientações; recursos alternativos por tamanho de tela para tablets.
- Textos em `strings.xml` (tradução e acessibilidade), dimensões em `dp` e fontes em `sp`.
- `contentDescription` em elementos sem texto; alvos de toque de pelo menos 48dp.
- Jetpack Compose é o padrão atual para telas novas; o livro usa Views XML, cujos conceitos continuam válidos.

## Dados e rede (Google Android, cap. 4 a 6)

- Persistência local com Room (camada sobre o SQLite do livro) e migrações versionadas.
- Content Providers só quando outros apps precisam acessar os dados (cap. 5).
- API REST com Retrofit/OkHttp ou Ktor; timeouts, novas tentativas com espera crescente e tratamento de falta de rede (cap. 6).
- Modo offline: grave localmente e sincronize depois; deixe o estado de sincronização visível.
- Contrato da API versionado; o app antigo continua instalado por meses, então o back-end não pode quebrá-lo.

## Hardware e permissões (Google Android, cap. 7 e 8)

- Peça permissões em tempo de execução, no momento em que o recurso é usado, explicando o motivo.
- Funcione de forma degradada quando a permissão for negada.
- Peça só o necessário; cada permissão a mais reduz confiança e aumenta o trabalho de revisão na loja.

## Segurança

- Nada de segredo de back-end dentro do APK; ele pode ser descompilado.
- Tokens em armazenamento criptografado (Keystore); HTTPS obrigatório (Network Security Config).
- Ofusque e reduza o código de release (R8).

## Entrega contínua do app (Entrega contínua em Android, cap. 1 a 5)

1. **Branches**: fluxo simples com integração frequente; branches de release só para estabilizar versões (cap. 2).
2. **Testes automatizados**: unitários na JVM para domínio e ViewModel, instrumentados com Espresso ou Compose Testing para fluxos críticos (cap. 3).
3. **Pipeline**: build, lint, testes e geração do AAB assinado a cada commit na branch principal; Gradle com cache (cap. 4).
4. **Assinatura**: chave de upload guardada no cofre do CI; Play App Signing para a chave final.
5. **Distribuição over-the-air** para testadores (Firebase App Distribution, faixas de teste interno e fechado do Play) antes da produção (cap. 5).
6. **Lançamento gradual** (staged rollout) no Google Play, acompanhando falhas (Crashlytics) e ANRs (Google Android, cap. 10).
7. Versão (`versionCode`) incrementada automaticamente pelo pipeline.

## Checklist

- [ ] Decisão nativo, híbrido, PWA ou web registrada com motivo
- [ ] Estado da tela sobrevive a rotação e morte do processo
- [ ] Nada de rede ou disco na thread principal
- [ ] Camadas separadas e testáveis; domínio sem dependência do Android
- [ ] Offline tratado; erros de rede com mensagem útil
- [ ] Permissões pedidas no contexto e com caminho alternativo
- [ ] Nenhum segredo no APK; tokens no Keystore; HTTPS obrigatório
- [ ] Pipeline gera AAB assinado e distribui para testadores
- [ ] Lançamento gradual com monitoramento de falhas

## Fontes

Resumos e paráfrases; consulte os livros para os exemplos completos. As obras têm direitos autorais e não devem ser copiadas. As APIs Android mudam rápido; confira a documentação atual em https://developer.android.com/.

- *Google Android: crie aplicações para celulares e tablets* (Casa do Código). Cap. 2 (funcionamento do Android), 3 (interface gráfica), 4 (SQLite), 5 (Content Providers), 6 (serviços REST), 7 (Google APIs), 8 (hardware), 9 (tablets), 10 (Google Play).
- *Entrega contínua em Android: Como automatizar a distribuição de apps* (Casa do Código). Cap. 1 (definições), 2 (branches), 3 (testes automatizados), 4 (ferramentas de integração e entrega), 5 (distribuição over-the-air).
- *A Web Mobile* (Casa do Código). Cap. 2 (estratégia mobile), 3 (app ou web), 4 (packaged apps).

Skills relacionadas: `ci-cd`, `design-responsivo`, `pwa-e-performance-percebida`, `heuristicas-de-usabilidade`, `tdd`, `arquitetura-ddd`.
