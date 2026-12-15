# Revisão de post

Checklist para quando o autor pede "revisa o post X". Termos em
`GLOSSARY.md` (Rascunho, Revisão, Aprovação, Concluído, Travado).

## Regra de ouro

Aponte problemas e faça perguntas. Nunca reescreva o post, nem como
sugestão de trecho pronto. No português, pode indicar a forma correta
de **uma palavra** ("'voce' → 'você'"); uma frase confusa só é
apontada, dizendo o que confunde.

## Antes de ler

- Leia o post inteiro em `site/posts/<slug>/index.qmd`.
- Se o autor disse que é um Rascunho **parcial**, revise só os trechos
  que ele declarou prontos e não cobre o que falta.
- Leia os posts já aprovados do mesmo módulo e do anterior, para
  conferir pré-requisitos e notação.
- Leia a linha do conceito em `study/PROGRESS.md`. Se o Início já
  passou de 3 semanas (4 no Módulo 0), avise no Resumo que o conceito
  está Travado. O aviso não bloqueia a Aprovação. Nunca edite o
  registro: quem o atualiza é o autor.
- Comece do zero: não há registro de Revisões anteriores. O texto atual
  é a fonte da verdade. Se o autor contestar um ponto, reavalie.

## Leitor-alvo

Um dev que esqueceu a matemática do ensino médio e leu os posts
anteriores do currículo.

## Etiquetas

Cada item recebe uma:

- **bloqueia**: a Aprovação não sai enquanto estiver aberto.
- **sugestão**: o autor decide se acata.

Toda pergunta feita na Revisão bloqueia até o autor responder no chat;
responder basta, mudar o texto é opcional.

## O que verificar, em ordem de prioridade

### 1. Matemática e técnica

- Refaça contas e derivações de forma independente.
- Rode os blocos NumPy e compare com a referência que o post declara
  (`numpy.linalg`, derivada numérica, resultado do livro).
- Se existir `study/<slug>/`, rode cada script com `uv run`: a
  conferência contra a referência está dentro dele.
- **bloqueia**: erro matemático ou técnico; código que não confere com
  a referência; script de `study/<slug>/` que falha.

### 2. Didática

- Pré-requisitos citados, com link para o post anterior.
- Intuição antes da formalização.
- Pelo menos um exemplo resolvido.
- Notação definida antes do uso.
- Notação consistente com os posts já aprovados.
- **bloqueia**: passo de raciocínio ausente que impede o leitor-alvo
  de acompanhar; notação que conflita dentro do próprio post.
- **sugestão**: notação diferente da dos posts anteriores; o resto.

### 3. Português e estilo

- **bloqueia**: erro que muda o sentido.
- **sugestão**: o resto.

### Formato

Confira o frontmatter (`date` e `draft` ficam de fora: mudam no commit
da Aprovação):

- slug em PT-BR, minúsculo, sem acentos, com hífens;
- `description` com uma frase;
- `categories` com o `"Módulo N"` certo.

Fora da regra: **bloqueia**.

### Concluído

- Pergunte se a meta de exercícios da fonte principal foi batida
  (≥ 80% no gabarito ou "Proficiente" no Khan).
- A partir do Módulo 1: o post diz contra qual referência o código foi
  checado, com link para `study/<slug>/` no GitHub, ou declara que o
  conceito não tem nada computável.
- Sem resposta ou sem declaração: **bloqueia**.

## Formato do feedback no chat

1. **Resumo**: número de bloqueios e de sugestões, e o veredito:
   "pronto para Aprovação" ou "não pronto".
2. Seções nesta ordem: Matemática/técnica → Didática → Português e
   estilo → Formato → Concluído. Seção sem problema: "nada a apontar".
3. Cada item: local (título da seção do post + trecho curto citado),
   etiqueta, o problema e, quando couber, uma pergunta.

Um Rascunho parcial é sempre "não pronto".

## Aprovação

Declare **"Aprovado"** só quando o post está completo, não sobra item
**bloqueia** aberto e toda pergunta foi respondida. Depois disso o
autor remove o `draft`, atualiza a `date` e marca o conceito como
Concluído em `study/PROGRESS.md` no mesmo commit. Você nunca
remove o `draft`.
