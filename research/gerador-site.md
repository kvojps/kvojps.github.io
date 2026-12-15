# Qual gerador de site estático atende o blog?

> Pesquisa para a issue [#3](https://github.com/kvojps/kvojps.github.io/issues/3). Data: 2026-12-14.
> Fontes: documentação oficial de cada ferramenta e a lista de releases no GitHub (`gh release list`), consultadas nessa data.

## Requisitos

Blog de estudos de matemática e IA, em PT-BR, publicado como *user site* do GitHub Pages (`kvojps.github.io`), com um único autor. Ele precisa de:

1. LaTeX confortável no Markdown (`$...$` inline, `$$...$$` em bloco), renderizado com KaTeX ou MathJax.
2. Destaque de sintaxe para Python.
3. Posts com `draft: true` que ficam fora do site publicado (ver **Rascunho** no `GLOSSARY.md`).
4. Deploy via GitHub Actions.
5. Pouca manutenção. A máquina local tem Node 24 e Python 3.14.

Também avaliamos se vale ter código **executável** nos posts.

## Versões atuais (releases estáveis no GitHub, 2026-12-14)

| Ferramenta | Versão | Data |
|---|---|---|
| Astro | `astro@7.5.1` | 2026-12-11 |
| Hugo | v0.172.3 | 2026-12-14 |
| Jekyll | v4.4.1 | 2025-01-29 |
| Quarto | v1.11.9 | 2026-10-30 |
| Zola | v0.23.6 | 2026-09-12 |
| Eleventy | v3.1.8 | 2026-11-03 |
| Material for MkDocs | 9.8.2 | 2026-11-19 (em modo de manutenção, ver abaixo) |

## Achados por ferramenta

### Quarto
- **Matemática:** `$` para inline e `$$` para bloco, renderizados por padrão com MathJax no HTML. Macros TeX (`\newcommand` etc.) são suportadas. ([Markdown Basics](https://quarto.org/docs/authoring/markdown-basics.html))
- **Blog nativo:** a página inicial é uma *listing* dos posts, do mais novo para o mais antigo, com categorias opcionais. ([Creating a Blog](https://quarto.org/docs/websites/website-blog.html))
- **Rascunhos:** `draft: true` no YAML do post. Com `draft-mode: gone` (o padrão), o post fica "vazio e sem links": sai das listings, da navegação, do sitemap e da busca. Ainda assim, **é gerada uma URL com página em branco**. No `quarto preview`, os rascunhos aparecem. ([Website Drafts](https://quarto.org/docs/websites/website-drafts.html))
- **Código executável:** precisa de Python e do pacote `jupyter`. Confira com `quarto check jupyter`. Com `freeze: auto`, um post só é reexecutado quando o fonte muda. Com `freeze: true`, nunca é reexecutado no render do projeto. O template de blog já liga `freeze: true` em `posts/_metadata.yml`. ([Using Python](https://quarto.org/docs/computations/python.html), [Creating a Blog](https://quarto.org/docs/websites/website-blog.html))
- **Deploy:** há uma action oficial (`quarto-dev/quarto-actions/setup@v2` + `publish@v2` com `target: gh-pages`). A documentação recomenda executar o código **só localmente** com `freeze` e versionar a pasta `_freeze`. Assim, o CI instala apenas o Quarto, sem Python. ([GitHub Pages](https://quarto.org/docs/publishing/github-pages.html))
- **Destaque de sintaxe:** vem do Pandoc e cobre Python. Não há o que configurar.

### Hugo
- **Matemática:** com a extensão `passthrough` do Goldmark, o LaTeX passa intacto para o HTML. Os delimitadores padrão são `\[ \]`/`$$` para bloco e `\( \)` para inline. Para usar `$...$` inline é preciso configurar isso, e aí o `$` fora de fórmulas tem de ser escapado. A renderização no navegador usa MathJax 4 ou KaTeX 0.18.4, por um partial que você mesmo escreve. ([Mathematics](https://gohugo.io/content-management/mathematics/))
- **KaTeX no build:** `transform.ToMath` renderiza o LaTeX em HTML/MathML durante o build, com KaTeX embutido, então a página não precisa de JS. Isso exige um render hook `render-passthrough.html`. ([transform.ToMath](https://gohugo.io/functions/transform/tomath/))
- **Rascunhos:** "By default, Hugo does not publish draft pages". Para incluí-los, use `--buildDrafts`. ([Page.Draft](https://gohugo.io/methods/page/draft/))
- **Deploy:** há um workflow oficial com `hugo build --gc --minify` e `actions/deploy-pages`. ([Host on GitHub Pages](https://gohugo.io/host-and-deploy/host-on-github-pages/))
- **Ponto de atenção:** a versão ainda é 0.x e sai release com muita frequência (três em quatro dias, de 11 a 14/12). Os templates são em Go, o tema é uma dependência externa, e mudanças que quebram compatibilidade acontecem entre versões 0.x.

### Astro
- **Requisito:** Node `v22.23.4` ou superior, só versões pares. O Node 24 local atende. ([Install](https://docs.astro.build/en/install-and-setup/))
- **Destaque de sintaxe:** Shiki por padrão, com o tema `github-dark`. ([Syntax Highlighting](https://docs.astro.build/en/guides/syntax-highlighting/))
- **Rascunhos:** **não há suporte embutido**. Você filtra na mão, com `getCollection('blog', ({ data }) => data.draft !== true)`. ([Content Collections](https://docs.astro.build/en/guides/content-collections/))
- **Matemática:** o processador Markdown padrão agora é o **Sätteri** (opção criada no `astro@6.4.0`), que **não executa plugins remark/rehype**. Para usar `remark-math` + `rehype-katex`, instale `@astrojs/markdown-remark` e configure `unified()`. Na configuração, `markdown.remarkPlugins` está *deprecated*. ([Configuration Reference](https://docs.astro.build/en/reference/configuration-reference/), [Sätteri](https://docs.astro.build/en/reference/markdown-processors/satteri/)) Não achei na documentação oficial uma receita de KaTeX para o Sätteri. O que existe é um port da comunidade (`satteri-katex`).
- **Deploy:** action oficial `withastro/action@v6` + `actions/deploy-pages@v5`. Em *user site*, `base` não é necessário. ([Deploy to GitHub Pages](https://docs.astro.build/en/guides/deploy/github/))
- **Ponto de atenção:** saíram duas versões *major* em 2026 (6 e 7), e o pipeline de Markdown trocou de motor. Para um blog com um autor só, é muita mudança para acompanhar.

### Jekyll
- **Matemática:** o kramdown usa `$$` **tanto para inline quanto para bloco**. `$` simples não é matemática. Um `|` dentro de LaTeX inline pode ser lido como tabela (use `\vert`). ([kramdown syntax](https://kramdown.gettalong.org/syntax.html#math-blocks)) Para quem escreve muita matemática, isso é desconfortável.
- **Rascunhos:** ficam numa pasta `_drafts/` sem data no nome e aparecem com `--drafts`. A documentação não usa o modelo `draft: true` no front matter que o glossário define. ([Posts](https://jekyllrb.com/docs/posts/))
- **GitHub Pages:** o build nativo só aceita plugins da lista suportada. O próprio GitHub agora recomenda Actions. ([About GitHub Pages and Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll))
- **Ponto de atenção:** exige um ambiente Ruby, que hoje não existe na máquina, e o último release é de janeiro de 2025.

### Zola
- **Rascunhos:** `draft = true` (front matter em TOML). Só entram com `--drafts`. ([Page](https://www.getzola.org/documentation/content/page/))
- **Destaque de sintaxe:** usa o Giallo, que lê gramáticas e temas do VS Code. ([Syntax Highlighting](https://www.getzola.org/documentation/content/syntax-highlighting/))
- **Matemática:** **não há nenhuma opção de matemática** na seção `[markdown]` da configuração. ([Configuration](https://www.getzola.org/documentation/getting-started/configuration/)) O KaTeX teria de entrar por JS no template, e o `_` dentro de `$...$` corre o risco de ser interpretado como ênfase pelo Markdown.
- **Ponto de atenção:** é um binário único e simples, mas também é 0.x e tem um ecossistema de temas pequeno.

### Alternativas descartadas
- **Material for MkDocs:** entrou em **modo de manutenção** em 11/11/2025 (só correções críticas, "por pelo menos 12 meses"). O sucessor é o Zensical. ([Blog do Material](https://squidfunk.github.io/mkdocs-material/blog/)) Não é bom ponto de partida em 2026-12.
- **Eleventy:** é estável (v3.1.8), mas matemática, rascunhos e blog são todos montados à mão. Sobre o Astro, a vantagem é pequena.

## Tabela de trade-offs

Legenda: ✅ nativo/fácil · ⚠️ funciona com configuração ou ressalva · ❌ ausente ou ruim

| Critério | Quarto | Hugo | Astro | Jekyll | Zola |
|---|---|---|---|---|---|
| `$...$` / `$$...$$` sem fricção | ✅ (Pandoc) | ⚠️ (passthrough + escapar `$`) | ⚠️ (trocar para `unified()` + plugins) | ❌ (`$$` para tudo) | ❌ (JS manual) |
| Renderizador de matemática | MathJax (padrão) | KaTeX no build ou MathJax/KaTeX no cliente | KaTeX via rehype | MathJax no cliente | KaTeX no cliente |
| Referências cruzadas de equações e callouts | ✅ | ❌ | ❌ | ❌ | ❌ |
| Destaque de Python | ✅ | ✅ (Chroma) | ✅ (Shiki) | ✅ (Rouge) | ✅ (Giallo) |
| `draft: true` fora do site | ⚠️ (excluído das listings, mas a URL vira página em branco) | ✅ | ⚠️ (filtro manual) | ⚠️ (pasta `_drafts/`) | ✅ (`draft = true` em TOML) |
| Deploy via Actions | ✅ (action oficial) | ✅ (workflow oficial) | ✅ (action oficial) | ✅ | ✅ |
| Dependências no CI | binário Quarto (com `freeze`, sem Python) | binário Hugo (+ Dart Sass, se usar) | Node + `node_modules` | Ruby + gems | binário Zola |
| Combina com o ambiente local | ✅ (Python 3.14) | ✅ (binário) | ✅ (Node 24) | ❌ (sem Ruby) | ✅ (binário) |
| Código executável no post | ✅ (Jupyter + `freeze`) | ❌ | ❌ | ❌ | ❌ |
| Liberdade de design | ⚠️ (temas Bootstrap/SCSS) | ✅ | ✅✅ | ✅ | ✅ |
| Rotatividade / manutenção | média (minor ~mensal) | média-alta (0.x, releases frequentes) | alta (2 majors em 2026) | baixa, porém estagnado | média (0.x) |

## Código executável vs. só blocos de código

**A favor de executar:**
- Num blog de matemática e IA, figuras (gráficos de funções, curvas de perda) e saídas numéricas geradas pelo próprio código não ficam desatualizadas em relação ao texto.
- O autor já escreve Python localmente (3.14), então o post vira prova de que o código roda.
- No Quarto, com `freeze: auto`, a execução acontece **só na máquina do autor**. O resultado vai para `_freeze/` e o CI não precisa de Python. Assim, o custo fica todo local. ([GitHub Pages](https://quarto.org/docs/publishing/github-pages.html))

**Contra:**
- Mais um estado para versionar (`_freeze/`) e mais uma dependência local (`jupyter`).
- Treinar redes longas dentro do post deixa o render lento. Nesses casos, o melhor é carregar resultados salvos ou usar trechos pequenos.
- Em Hugo, Astro, Jekyll e Zola, executar exigiria um pipeline externo (`jupyter nbconvert` → Markdown). Isso é manutenção extra.

**Conclusão:** vale a pena **desde que seja opcional por post**. O Quarto aceita isso naturalmente: um post `.md` ou `.qmd` sem células executáveis é só Markdown. As células Python ficam para os conceitos em que a saída ou o gráfico ajuda a explicar.

## Recomendação

**Quarto**, com `execute: freeze: auto` em `_quarto.yml` e deploy por `quarto-dev/quarto-actions` (só o binário no CI, sem Python).

Motivos:
1. É o único com LaTeX "do jeito que se escreve em papel" (`$`/`$$` via Pandoc), referências cruzadas de equações e callouts, tudo sem configuração. Para um currículo que vai do pré-cálculo a Transformers, isso é o mais importante.
2. É o único em que código Python executável é uma funcionalidade nativa, e o `freeze` mantém o CI simples.
3. Tem um template de blog pronto (listing, categorias, RSS) e `draft: true` funciona direto, com o mesmo nome do glossário.
4. Para um autor só, a manutenção é baixa: um binário, sem `node_modules`, sem tema externo para acompanhar.

**Ressalvas:**
- Com `draft-mode: gone` (o padrão), o rascunho gera **uma URL com página em branco**. O conteúdo não vaza, mas o repositório é público, então o fonte do rascunho fica visível no GitHub de qualquer forma.
- O design é menos livre (Bootstrap/SCSS). Para um blog de estudos, isso é aceitável.
- O Python 3.14 local precisa passar no `quarto check jupyter` antes do primeiro post executável. Não verifiquei isso nesta pesquisa.

**Plano B: Hugo.** Escolha o Hugo se o autor abrir mão de código executável e quiser um site mais rápido e personalizável. Com `transform.ToMath`, o KaTeX é renderizado no build, sem JS, e os rascunhos saem do site corretamente. O custo é configurar delimitadores e um render hook, e acompanhar um projeto 0.x que lança versões com muita frequência.

**Não recomendados:** Jekyll (`$$` para inline, exige Ruby, projeto parado), Astro (churn alto e matemática fora do pipeline padrão desde o Sätteri), Zola (sem matemática nativa) e Material for MkDocs (em modo de manutenção).
