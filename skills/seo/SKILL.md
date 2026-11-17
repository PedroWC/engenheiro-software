---
name: seo
description: Use ao criar ou revisar páginas públicas que precisam ser encontradas em buscadores, ao definir títulos, meta descriptions, URLs, estrutura de cabeçalhos, dados estruturados (schema.org), sitemap, robots.txt e canonical, ou ao escolher renderização (SSR, SSG, SPA) pensando em indexação. Baseado em SEO Prático - Seu Site na Primeira Página das Buscas (Casa do Código).
---

# SEO técnico

SEO é fazer uma página ser encontrada por quem procura exatamente o que ela oferece. Parte do trabalho é conteúdo e reputação (links), mas uma parte grande é engenharia: HTML correto, URLs estáveis, páginas rápidas e conteúdo que o robô consegue ler. Esta skill foca no que o desenvolvedor controla.

## Quando usar

- Site institucional, blog, catálogo de produtos ou qualquer página pública que precisa de tráfego orgânico.
- Escolher entre SPA, SSR ou geração estática para um site público.
- Migrar URLs ou domínio sem perder posições.
- Página que não aparece no Google ou aparece com título e descrição ruins.

Não se aplica a áreas logadas e painéis internos; nesses casos, bloqueie a indexação.

## Pesquisa de palavras-chave (cap. 2 e 4)

- Descubra como o público descreve o problema, não como a empresa descreve o produto.
- Uma intenção principal por página; evite várias páginas competindo pela mesma busca.
- Entenda a intenção: informação, navegação ou compra. A página deve responder à intenção.

## HTML que o buscador entende (cap. 6)

- `<title>` único por página, com a palavra-chave no começo e cerca de 50 a 60 caracteres.
- `<meta name="description">` única, que resuma e convide ao clique (cerca de 150 a 160 caracteres).
- Um `<h1>` por página; `h2` e `h3` em hierarquia que reflete o conteúdo.
- Imagens com `alt` descritivo e nome de arquivo legível.
- Links com texto descritivo ("ver planos de hospedagem"), não "clique aqui".
- `lang` correto no `<html>`; `hreflang` para versões em outros idiomas.

```html
<html lang="pt-BR">
<head>
  <title>Hospedagem Node.js gerenciada | Empresa</title>
  <meta name="description" content="Publique APIs Node.js e Bun com deploy automático, HTTPS e backup diário. Teste grátis por 14 dias.">
  <link rel="canonical" href="https://www.exemplo.com.br/hospedagem/nodejs">
  <meta property="og:title" content="Hospedagem Node.js gerenciada">
</head>
```

## Estrutura e URLs (cap. 7)

- URLs curtas, legíveis, em minúsculas e com hífen: `/blog/entrega-continua-com-bun`.
- Hierarquia rasa: páginas importantes a poucos cliques da home; menu e breadcrumbs ajudam usuário e robô.
- **Canonical** para conteúdo acessível por mais de uma URL (filtros, parâmetros de rastreamento).
- Mudou a URL? **Redirecionamento 301** da antiga para a nova, sem cadeias de redirecionamentos.

## Dados estruturados e resultados ricos (cap. 8)

- Marque produtos, artigos, FAQs, eventos, avaliações e empresa local com schema.org em **JSON-LD**.
- Valide com a ferramenta de testes de resultados ricos do buscador.
- Para negócio local, mantenha nome, endereço e telefone iguais no site e nos perfis de localização.

## Detalhes técnicos (cap. 11)

- `robots.txt` para orientar o rastreamento (não para esconder dado sensível; ele é público).
- `sitemap.xml` gerado automaticamente com as URLs canônicas e a data de modificação.
- `noindex` em páginas de busca interna, carrinho, áreas logadas e ambientes de homologação.
- HTTPS em tudo; versão com e sem `www` unificada por 301.
- Desempenho e Core Web Vitals contam: veja a skill `pwa-e-performance-percebida`.
- Páginas 404 com status 404 de verdade (não 200), e 410 para conteúdo removido de propósito.

## Renderização e JavaScript

- Conteúdo importante precisa estar no HTML entregue. Para páginas públicas, prefira **SSG** (geração estática) ou **SSR** (Next.js, Astro, Nuxt) a uma SPA que monta tudo no navegador.
- Links de navegação como `<a href>` reais, não só `onClick`.
- Metadados por rota gerados no servidor.

## Links e autoridade (cap. 9 e 10)

- Links de outros sites relevantes continuam sendo sinal forte; consiga-os com conteúdo útil, não comprando.
- Links internos bem distribuídos dão contexto às páginas importantes.
- Evite esquemas de troca de links e conteúdo duplicado copiado de terceiros; podem gerar penalidade.

## Medição (cap. 5 e 12)

- Cadastre o site no Search Console (e no Bing Webmaster Tools); acompanhe indexação, erros de rastreamento e consultas.
- Meça tráfego orgânico e conversão, não só posição.

## Checklist de página pública

- [ ] `title` e `meta description` únicos e descritivos
- [ ] Um `h1`, hierarquia de cabeçalhos coerente
- [ ] URL legível e canonical definido
- [ ] Conteúdo principal presente no HTML do servidor
- [ ] Imagens com `alt` e otimizadas
- [ ] Dados estruturados em JSON-LD validados
- [ ] Incluída no sitemap; não bloqueada por `robots.txt` nem `noindex`
- [ ] HTTPS, 301 para variações de domínio, 404 real para página inexistente
- [ ] Core Web Vitals dentro da meta

## Fontes

Resumos e paráfrases; consulte o livro para os exemplos completos. A obra tem direitos autorais e não deve ser copiada. Os buscadores mudam critérios com frequência; confira a documentação atual (Google Search Central).

- *SEO Prático: Seu Site na Primeira Página das Buscas* (Casa do Código). Cap. 1 e 2 (buscadores e tipos de busca), 3 (planejamento do site), 4 (keyword research), 5 (ferramentas), 6 (HTML), 7 (design, estrutura e organização), 8 (microformatos e localização), 9 e 10 (link building), 11 (detalhes técnicos), 12 (ferramentas e WordPress).
- *Desconstruindo a Web*, para status HTTP, redirecionamentos e cache.

Skills relacionadas: `pwa-e-performance-percebida`, `design-responsivo`, `acessibilidade-web`, `wireframe-e-prototipo`.
