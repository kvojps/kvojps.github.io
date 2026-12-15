# Fontes que servem de espinha dorsal do currículo

Pesquisa para a issue [#2](https://github.com/kvojps/kvojps.github.io/issues/2).
Links e disponibilidade conferidos em **2026-12-14** nas páginas oficiais de cada recurso.

**Pergunta:** quais livros, cursos e vídeos (de preferência gratuitos, em PT-BR ou EN) cobrem o caminho do pré-cálculo até implementar redes neurais e um Transformer pequeno do zero (Python/NumPy), para alguém com base matemática fraca e 6–8 h/semana?

## Resposta curta

| Módulo | Fonte principal | Fonte de apoio | Exercícios com solução? | Idioma |
|---|---|---|---|---|
| 0. Pré-cálculo | Khan Academy (pt) — Pré-cálculo e a trilha de Álgebra | OpenStax *Precalculus 2e* | Khan: sim (feedback imediato). OpenStax: respostas dos ímpares | PT-BR / EN |
| 1. Cálculo (1 variável) | 3Blue1Brown *Essence of calculus* (intuição) + OpenStax *Calculus Vol. 1* | MIT OCW 18.01SC | OpenStax: ímpares. MIT: listas e provas com solução completa | EN (legendas) |
| 1b. Cálculo multivariável | Khan Academy (pt) — Cálculo multivariável | *Mathematics for Machine Learning* (MML), cap. 5 | Khan: sim. MML: exercícios, solução só parcial | PT-BR / EN |
| 2. Álgebra linear | 3Blue1Brown *Essence of linear algebra* + MIT OCW 18.06SC (Strang) | MML, caps. 2–4 | MIT 18.06SC: listas e provas com solução | EN |
| 3. Probabilidade/estatística | Blitzstein & Hwang, *Introduction to Probability* + vídeos Stat 110 | Khan Academy (pt) — Estatística e probabilidade; MML cap. 6 | Blitzstein: soluções oficiais dos exercícios marcados com "s" | EN / PT-BR |
| 4. Otimização | MML, cap. 7 (*Continuous Optimization*) | d2l.ai (pt), cap. 9 "Otimização"; notas CS231n | MML: exercícios, solução só parcial | EN / PT-BR |
| 5. Redes neurais | Karpathy *Neural Networks: Zero to Hero*, aulas 1–5 | 3Blue1Brown *Neural networks* caps. 1–4; notas CS231n (NumPy) | Karpathy: exercícios na descrição dos vídeos, sem gabarito | EN |
| 6. Transformer | Karpathy "Let's build GPT" + d2l.ai (pt) caps. 10–11 | Jay Mody, *GPT in 60 Lines of NumPy*; 3Blue1Brown caps. 5–7; artigo *Attention Is All You Need* | d2l: exercícios sem gabarito oficial | EN / PT-BR |

**Recomendação de espinha dorsal:** Khan Academy em português para o Módulo 0 e para o cálculo multivariável (ritmo lento, exercícios com correção automática, em PT-BR). Depois, 3Blue1Brown para a intuição de cada assunto, com livro ou curso com gabarito para a prática (OpenStax, MIT OCW, Blitzstein). O *Mathematics for Machine Learning* (MML) funciona como "ponte" da matemática para ML (caps. 2–7). Por fim, Karpathy + d2l.ai para redes neurais e Transformer, **portando o código de PyTorch para NumPy** (ver "Ressalvas").

## Detalhamento por módulo

### Módulo 0 — Pré-cálculo (ritmo lento)

**Khan Academy em português** — <https://pt.khanacademy.org/math/precalculus> (e trilha de base: <https://pt.khanacademy.org/math/algebra-home>, <https://pt.khanacademy.org/math/math1>)
- **Exercícios com solução:** sim. Cada unidade tem vídeos, artigos, exercícios de prática com correção imediata ("acerte 3 de 4 para subir de nível") e teste da unidade. Vídeos com transcrição em português.
- **Pré-requisito:** nenhum além da aritmética. Dá para recuar até Pré-álgebra (<https://pt.khanacademy.org/math/pre-algebra>) se aparecer lacuna.
- **Por quê:** é a única opção completa em PT-BR com prática corrigida automaticamente, o que permite o ritmo lento pedido. O curso de Pré-cálculo (dentro de "Matemática Avançada") cobre funções compostas e inversas, trigonometria, números complexos, **matrizes**, probabilidade e combinatória, séries e limites.
- **Ressalva:** parte do conteúdo ainda aparece em inglês ou com título parcialmente traduzido.

**OpenStax — *Precalculus 2e*** — <https://openstax.org/details/books/precalculus-2e>
- **Gratuito:** sim, PDF e versão web. Licença CC BY-NC-SA.
- **Exercícios com solução:** "Try It" com todas as respostas. Seções, revisão e teste prático têm as respostas **dos ímpares** no Answer Key (pág. 1245 do PDF). As respostas dos pares são só para professores.
- **Pré-requisito:** álgebra do ensino médio. O livro tem 1411 páginas: use-o como banco de exercícios, não para ler de capa a capa.
- **Por quê:** livro-texto universitário revisado, com muitos exercícios graduados. Complementa o Khan quando você quiser praticar no papel.

### Módulo 1 — Cálculo (uma variável e multivariável)

**3Blue1Brown — *Essence of calculus*** (12 vídeos) — <https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr>
- **Exercícios:** não tem. Serve para a intuição (derivada, regra da cadeia, integral). Assista antes de cada bloco de exercícios.
- **Pré-requisito:** Módulo 0.

**OpenStax — *Calculus Volume 1*** (e Vol. 3 para multivariável) — <https://openstax.org/details/books/calculus-volume-1>, <https://openstax.org/details/books/calculus-volume-3>
- **Gratuito:** sim, CC BY-NC-SA.
- **Exercícios com solução:** respostas dos ímpares no Answer Key do livro e no *Student Solution Guide* (página de recursos do aluno). Os pares são só para professores.
- **Pré-requisito:** pré-cálculo.

**MIT OCW 18.01SC — Single Variable Calculus** — <https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/> (alternativa mais rigorosa)
- Formato "Scholar" para estudo independente. CC BY-NC-SA 4.0.

**Khan Academy em português — Cálculo multivariável** — <https://pt.khanacademy.org/math/multivariable-calculus>
- **Exercícios com solução:** sim (correção automática).
- **Conteúdo:** 5 unidades: funções multivariáveis, derivadas (parciais, **gradiente**, jacobiano), aplicações (otimização, **multiplicadores de Lagrange**), integrais, e Green/Stokes/divergência. Para IA, as unidades 1–3 bastam.
- **Por quê:** em PT-BR e cobre exatamente o que importa para backprop (gradiente, regra da cadeia multivariável).

**MIT OCW 18.02SC — Multivariable Calculus** — <https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/> (alternativa)
- Aulas e recitações em vídeo, exemplos resolvidos, listas **com solução**, provas 1–4 e final **com solução**. CC BY-NC-SA 4.0.

**MML, cap. 5 "Vector Calculus"** (ver Módulo 2) faz a ponte: gradientes de matrizes, backprop e diferenciação automática.

### Módulo 2 — Álgebra linear

**3Blue1Brown — *Essence of linear algebra*** (16 vídeos) — <https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab>
- **Exercícios:** não tem. A melhor fonte de intuição geométrica (transformação linear, determinante, autovetores).
- **Pré-requisito:** Módulo 0 (o Khan Pré-cálculo já apresenta matrizes).

**MIT OCW 18.06SC — Linear Algebra (Gilbert Strang)** — <https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/>
- **Gratuito:** sim. CC BY-NC-SA 4.0. "Designed for independent study."
- **Exercícios com solução:** sim. Listas com solução, vídeos de resolução de problemas para cada tópico, provas completas com solução.
- **Pré-requisito:** pré-cálculo. Não exige cálculo.
- **Ressalva:** o livro-texto do Strang (*Introduction to Linear Algebra*) é pago, mas as notas e os vídeos do curso bastam.

***Mathematics for Machine Learning*** (Deisenroth, Faisal, Ong; Cambridge University Press, 2020) — página: <https://mml-book.github.io/>, PDF: <https://mml-book.github.io/book/mml-book.pdf>
- **Gratuito:** sim. PDF "for personal use only", sem redistribuição (versão de 2024-01-15 no PDF).
- **Conteúdo da Parte I:** 2 Álgebra linear · 3 Geometria analítica · 4 Decomposições de matrizes · 5 Cálculo vetorial · 6 Probabilidade · 7 Otimização contínua.
- **Exercícios com solução:** há exercícios no fim dos capítulos. O manual de soluções completo é **só para professores** (via Cambridge). A página oferece exercícios extras com solução (Overleaf) e as soluções dos notebooks de regressão linear, PCA e GMM.
- **Pré-requisito:** os autores miram o "gap" entre a matemática do ensino médio e os livros de ML. Na prática, é denso: use-o **depois** do 3B1B/Khan/MIT de cada tema, como ponte para ML.
- **Ressalva:** o link `https://mml-book.com/book/mml-book.pdf` (citado na própria página) hoje redireciona para a home, não para o PDF. Use o link `mml-book.github.io` acima.

### Módulo 3 — Probabilidade e estatística

**Blitzstein & Hwang — *Introduction to Probability* (2ª ed.) + Stat 110 (Harvard)**
- **Livro:** o domínio oficial <http://probabilitybook.net> redireciona para um PDF no Google Drive ("Blitzstein Hwang Probability.pdf"). A edição impressa é da CRC/Routledge.
- **Vídeos:** *Statistics 110: Probability* (35 aulas) — <https://www.youtube.com/playlist?list=PL2SOU6wwxB0uwwH80KTQ6ht66KWxbzTIo>
- **Exercícios com solução:** os exercícios marcados com "s" têm soluções oficiais em PDF no site do Stat 110 (<https://stat110.hsites.harvard.edu/>, antigo `stat110.net`). A editora cita "solutions to selected exercises" e problemas extras no site do autor.
- **Pré-requisito:** cálculo de uma variável (integrais aparecem cedo, nas distribuições contínuas). Faça depois do Módulo 1.
- **Por quê:** referência didática de probabilidade com muita intuição e histórias. Cobre variáveis aleatórias, esperança, distribuições, Normal multivariada e cadeias de Markov.
- **Ressalva de verificação:** o site do Stat 110 bloqueia acesso automatizado (HTTP 403). A existência do PDF de soluções foi confirmada pelo índice de busca e pela página da editora, mas não abri o arquivo.

**Khan Academy em português — Estatística e probabilidade** — <https://pt.khanacademy.org/math/statistics-probability>
- 16 unidades com exercícios corrigidos. Bom como entrada lenta antes do Blitzstein, ou só para a estatística descritiva e inferencial.

**MML, cap. 6** cobre o recorte de probabilidade usado em ML (Gaussiana, Bayes, mudança de variáveis).

### Módulo 4 — Otimização

**MML, cap. 7 "Continuous Optimization"** — PDF acima.
- Gradiente descendente, momento, SGD, otimização com restrições e Lagrange, convexidade. Tem exercícios (solução só parcial, ver Módulo 2).
- **Pré-requisito:** cálculo multivariável (gradiente) e álgebra linear.
- **Por quê:** é a ponte direta entre o cálculo e o treinamento de redes, sem a profundidade desnecessária de um livro de otimização convexa (ex.: Boyd).

**Dive into Deep Learning (d2l.ai) em português, cap. 9 "Otimização"** — <https://pt.d2l.ai/chapter_optimization/index.html>
- GD, SGD, momento, Adam/AdamW, *schedules* de taxa de aprendizado, com código. Texto CC BY-SA 4.0, código sob licença MIT modificada.
- **Exercícios:** sim, ao fim de cada seção. Sem gabarito oficial: só discussão no fórum.

**CS231n (Stanford), notas "Optimization: SGD"** — <https://cs231n.github.io/optimization-1/> — curtas, orientadas a implementação.

### Módulo 5 — Redes neurais do zero

**Andrej Karpathy — *Neural Networks: Zero to Hero*** — <https://karpathy.ai/zero-to-hero.html>, código: <https://github.com/karpathy/nn-zero-to-hero> (licença MIT)
- Aulas: 1 micrograd (backprop do zero) · 2 makemore (bigramas) · 3 MLP · 4 Ativações, gradientes, BatchNorm · 5 *Becoming a Backprop Ninja* (backprop manual) · 6 WaveNet · 7 *Let's build GPT* · 8 Tokenizer GPT.
- **Exercícios:** estão na descrição de cada vídeo. A aula 5 tem um notebook Colab de exercícios, com a resolução no próprio vídeo. Não há gabarito separado.
- **Pré-requisito declarado:** "solid programming (Python), intro-level math (e.g. derivative, gaussian)".
- **Por quê:** é o melhor caminho "do zero" em código. A aula 1 é Python puro (sem framework) e a aula 5 faz todo o backprop à mão, que é exatamente o que um MLP em NumPy precisa.

**3Blue1Brown — *Neural networks*** (playlist com 10 vídeos) — <https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi>
- Caps. 1–4 (o que é uma rede neural, gradiente descendente, backprop, cálculo do backprop): intuição visual antes do Karpathy.

**CS231n — notas de redes neurais** — <https://cs231n.github.io/> (Módulo 1: classificação linear, otimização, backprop, *Neural Networks Parts 1–3*, *Minimal Neural Network Case Study*)
- O *case study* treina um classificador softmax e uma rede de 2 camadas **em NumPy puro**, um modelo direto para os posts. As tarefas de programação do curso (Spring 2026) existem, mas não há soluções oficiais públicas.

**Nota:** *Neural Networks and Deep Learning* (Michael Nielsen), muito recomendado em listas antigas, **foi retirado do ar**: o site <https://neuralnetworksanddeeplearning.com/> hoje só tem um aviso do autor. Não use como fonte.

### Módulo 6 — Transformer pequeno do zero

**Karpathy — "Let's build GPT: from scratch, in code, spelled out."** — <https://www.youtube.com/watch?v=kCc8FmEb1nY>, código: <https://github.com/karpathy/ng-video-lecture>
- **Pré-requisito declarado:** as aulas de makemore anteriores ("tensor and PyTorch nn basics" são pressupostos).
- **Por quê:** constrói um GPT pequeno (decoder-only) treinado em Shakespeare, passo a passo. É o alvo final do currículo, mas em PyTorch.

**d2l.ai em português — caps. 10 "Atenção" e 11 "Transformers"** — <https://pt.d2l.ai/chapter_attention/index.html>, <https://pt.d2l.ai/chapter_transformers/index.html>
- Consultas/chaves/valores, *scoring* e máscara, multi-head, informação posicional, bloco Transformer, GPT decoder-only, KV cache. Exercícios ao fim das seções, sem gabarito oficial.
- **Por quê:** é o texto de referência em PT-BR com equações e código lado a lado.

**Apoios:**
- **Jay Mody — *GPT in 60 Lines of NumPy*** (jan/2023) — <https://jaykmody.com/blog/gpt-from-scratch/>. GPT-2 em **NumPy puro**, mas **só o forward pass** (carrega os pesos do GPT-2; o treino não é implementado). Pré-requisito: Python, NumPy e noções de redes neurais. Ótima referência para a versão NumPy do forward.
- **3Blue1Brown, caps. 5–7** (*Transformers, the tech behind LLMs*; *Attention in transformers, step-by-step*; *How might LLMs store facts*) — <https://www.3blue1brown.com/lessons/gpt/>, <https://www.3blue1brown.com/lessons/attention/>, <https://www.3blue1brown.com/lessons/mlp/>.
- **Artigo original** — Vaswani et al., *Attention Is All You Need* — <https://arxiv.org/abs/1706.03762>.
- *The Annotated Transformer* (Harvard NLP, v2022) — <https://nlp.seas.harvard.edu/annotated-transformer/>: encoder-decoder completo em PyTorch. Opcional, mais pesado que o necessário.

## Ressalvas e consequências para o currículo

1. **Nenhuma fonte principal de redes neurais/Transformer usa NumPy.** Karpathy, d2l.ai e o *Annotated Transformer* usam PyTorch (o d2l também JAX/TF/MXNet). Só o CS231n (MLP) e o Jay Mody (forward do GPT) são NumPy. Implicação: o trabalho autoral dos posts será **portar para NumPy e escrever o backward à mão**. A aula 5 do Karpathy (*Backprop Ninja*) é o treino certo para isso. Treinar um Transformer em NumPy exige backward manual de atenção, softmax e layernorm, sem autograd.
2. **Gabaritos completos são raros nas fontes de "ponte"** (MML, d2l, Karpathy). Os gabaritos sólidos estão no Khan (automático), no OpenStax (ímpares), no MIT OCW (completos) e no Blitzstein (exercícios "s"). Convém fazer a prática "com gabarito" nas fontes de base e usar as de ponte para aplicar.
3. **PT-BR:** Khan Academy (pré-cálculo, cálculo multivariável, estatística) e d2l.ai (otimização, atenção, Transformers) têm versão em português. O resto é EN. Os vídeos do 3B1B e do Karpathy estão em inglês; não verifiquei legendas em PT-BR.
4. **Ordem sugerida:** 0 Pré-cálculo → 2 Álgebra linear (pode começar em paralelo, porque não depende de cálculo) → 1 Cálculo → 3 Probabilidade → 4 Otimização → 5 Redes neurais → 6 Transformer.

## Fontes consultadas

- Khan Academy (pt): <https://pt.khanacademy.org/math/precalculus>, <https://pt.khanacademy.org/math/matematica-avancada>, <https://pt.khanacademy.org/math/multivariable-calculus>, <https://pt.khanacademy.org/math/statistics-probability>. O site bloqueia acesso automatizado; o conteúdo foi conferido pelo índice de busca restrito ao domínio.
- OpenStax: API do CMS (`openstax.org/apps/cms/api/v2/pages/?type=books.Book`) para licença e estado "live"; prefácios dos PDFs oficiais de *Precalculus 2e* e *Calculus Volume 1* para a política de respostas.
- MIT OCW: páginas dos cursos 18.01SC, 18.02SC e 18.06SC.
- MML: <https://mml-book.github.io/> e o PDF oficial (página de copyright e prefácio).
- Stat 110 / Blitzstein: <http://probabilitybook.net> (redirecionamento), página da editora <https://www.routledge.com/Introduction-to-Probability-Second-Edition/Blitzstein-Hwang/p/book/9781138369917>, playlist oficial no YouTube.
- 3Blue1Brown: playlists oficiais (títulos e número de vídeos) e páginas de lição em 3blue1brown.com.
- Karpathy: <https://karpathy.ai/zero-to-hero.html>, README de <https://github.com/karpathy/nn-zero-to-hero>, títulos dos vídeos via oEmbed do YouTube.
- d2l.ai: <https://d2l.ai/> e <https://pt.d2l.ai/> (licença, frameworks, capítulos).
- CS231n: <https://cs231n.github.io/> e <https://cs231n.github.io/neural-networks-case-study/>.
- Jay Mody: <https://jaykmody.com/blog/gpt-from-scratch/>.
- Nielsen: <https://neuralnetworksanddeeplearning.com/> (aviso de retirada).
