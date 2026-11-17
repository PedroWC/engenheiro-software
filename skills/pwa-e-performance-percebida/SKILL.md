---
name: pwa-e-performance-percebida
description: Use ao transformar um front em PWA (manifest, service worker, cache offline, instalação, armazenamento local) ou ao melhorar a velocidade que o usuário sente (Core Web Vitals LCP/INP/CLS, caminho crítico de renderização, imagens, fontes, Lighthouse) Baseado em Progressive web apps com React, Desconstruindo a Web e Introdução e boas práticas em UX Design.
---

# PWA e performance percebida

Velocidade é parte do design. Uma página lenta é uma página com UX ruim, perde conversão e posição na busca. PWA leva a web para onde só apps nativos iam: funcionar offline, ser instalada e reabrir instantaneamente.

## Como o navegador desenha a página (o caminho crítico)

DNS → TCP → TLS → HTTP → **parse do HTML (DOM)** → **parse do CSS (CSSOM)** → render tree → **layout** → **paint** → composição. Consequências práticas:

- CSS bloqueia a renderização: CSS crítico inline e o resto carregado depois; nada de `@import` em cascata.
- JS bloqueia o parser: `defer` ou `type="module"`; `async` só para scripts independentes.
- Cada domínio novo custa DNS + TCP + TLS: use `preconnect` para os essenciais e hospede fontes no próprio domínio.
- HTTP/2 e HTTP/3 multiplexam: não precisa mais juntar tudo em um arquivo gigante; divida por rota.

## Core Web Vitals (meça no campo, não só no laboratório)

| Métrica | O que mede | Bom | Principais alavancas |
|---|---|---|---|
| **LCP** | Quando o maior elemento aparece | ≤ 2,5 s | Imagem principal com `fetchpriority="high"`, sem lazy; SSR/SSG; CDN; cache |
| **INP** | Atraso da resposta às interações | ≤ 200 ms | Menos JS; quebrar tarefas longas (`scheduler.yield`, `requestIdleCallback`); evitar re-render em cascata |
| **CLS** | Quanto o layout pula | ≤ 0,1 | `width`/`height` ou `aspect-ratio` em mídia; reservar espaço de anúncio/banner; fonte com fallback ajustado |

Ferramentas: Lighthouse e PageSpeed Insights (laboratório), biblioteca `web-vitals` enviando para o seu analytics (campo), aba Performance do DevTools com CPU 4× mais lenta e rede 4G lenta.

**Orçamento de performance** no CI (Lighthouse CI): por exemplo, JS inicial ≤ 170 KB comprimido, LCP ≤ 2,5 s em mobile. Quebrou o orçamento, o PR não entra.

## Percepção

- Mostre algo útil rápido: esqueleto da página, conteúdo acima da dobra primeiro.
- Atualização otimista e prefetch da próxima tela provável (`<link rel="prefetch">`, prefetch de rota no hover).
- Ações acima de 1 s com progresso; acima de 10 s, em segundo plano com aviso ao terminar.

## PWA

### Requisitos
- Servida por **HTTPS**.
- **Web App Manifest** (`manifest.webmanifest`): `name`, `short_name`, `start_url`, `display: standalone`, `theme_color`, `background_color`, ícones 192 e 512 px e ícone `maskable`.
- **Service worker** registrado, com resposta offline para a navegação.
- Responsiva e acessível (sem isso não é "progressiva").

### Estratégias de cache (Workbox)

| Recurso | Estratégia |
|---|---|
| Shell do app (HTML, CSS, JS versionados) | Precache na instalação |
| Assets com hash no nome | Cache first |
| Dados de API que podem estar um pouco velhos | Stale-while-revalidate |
| Dados que precisam estar atuais | Network first com fallback para cache |
| Página offline | Fallback de navegação |

### Armazenamento local
- `localStorage` só para preferências pequenas (síncrono, só texto).
- **IndexedDB** (via `idb` ou Dexie) para dados estruturados e arquivos; a Cache API para respostas HTTP.
- Sincronização em segundo plano ou fila de envio para ações feitas offline, com indicação clara de "pendente" na interface.
- Peça `navigator.storage.persist()` se o dado offline for importante.

### Atualização e instalação
- Nova versão do service worker: avise "Nova versão disponível. Atualizar" em vez de recarregar no meio da tarefa.
- Botão de instalar só depois que a pessoa viu valor (evento `beforeinstallprompt`), nunca na primeira tela.
- Notificações push só com pedido contextual e valor claro.

## SEO ligado à experiência

Performance, mobile e HTML semântico também contam para a busca. Para títulos, meta descriptions, URLs, dados estruturados, sitemap e escolha de SSR/SSG em páginas públicas, use a skill `seo`. O que esta skill garante: conteúdo importante no HTML renderizado e Core Web Vitals no "bom".

## Checklist

- [ ] LCP, INP e CLS medidos no campo e dentro do "bom" no p75 mobile.
- [ ] Orçamento de performance no CI.
- [ ] CSS crítico, JS com `defer`/módulos, divisão por rota.
- [ ] Imagens responsivas, modernas e com tamanho reservado.
- [ ] Manifest completo, service worker com estratégia por tipo de recurso, página offline.
- [ ] Fluxo de atualização do service worker sem perder dados.
- [ ] Lighthouse: Performance, Acessibilidade, Boas práticas e SEO acima de 90.

## Fontes

Resumos com palavras próprias. As obras têm direitos autorais e não devem ser copiadas.

- *Progressive web apps - Construa aplicações progressivas com React* (Casa do Código). Cap. 1 (requisitos de uma aplicação progressiva), 7 (dados e arquivos no navegador, verificação manual e automática dos requisitos) e 8 (produção e relatório do Lighthouse).
- *Desconstruindo a Web* (Casa do Código). Cap. 3–5 (DNS, HTTP, HTTP/2, TLS) e 9 (parse de HTML e CSS, render tree, layout e painting).
- *Introdução e boas práticas em UX Design* (Casa do Código). Cap. 10 (o impacto da performance das páginas).
- *A Web Mobile* (Casa do Código). Cap. 3–4 (app ou web, packaged apps) e 20 (carregamento condicional).

Skills relacionadas: `design-responsivo`, `seo`, `redes-e-http`, `componentes-de-interface`, `microinteracoes-e-animacao`.
