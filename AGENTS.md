## Language

Use English for directory names, code identifiers, and commit messages.
Project documentation and blog posts are written in Portuguese (PT-BR).

## Commits

Mensagens de commit seguem o padrão Conventional Commits
(`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:` etc.).

## Fluxo de trabalho

- Planejamento do currículo e do blog: `wayfinder`, sobre o mapa
  (issue com o rótulo `wayfinder:map`).
- Mudanças no site: `grill-with-docs` → `to-spec` → `to-tickets` →
  `implement` ou `implement-spec`.

Cada etapa só roda quando o usuário a pede explicitamente. Ao concluir
uma etapa, não inicie a seguinte por conta própria.

## Posts e revisão

- O autor escreve os posts. Agentes nunca escrevem nem reescrevem o
  texto de um post, nem como sugestão de trecho pronto.
- Um post novo nasce como Rascunho (`draft: true`) na `main`.
- A Revisão acontece no chat quando o autor pede ("revisa o post X"):
  aponte problemas e faça perguntas, nesta prioridade: correção
  matemática/técnica, clareza didática, português e estilo.
  Antes de revisar, leia `docs/agents/post-review.md`.
- Só o autor remove o `draft`, e só depois da Aprovação.

## Agent skills

### Issue tracker

Issues e o mapa do wayfinder vivem no GitHub Issues de
`kvojps/kvojps.github.io`, via `gh`.
Antes de criar ou atualizar tickets, leia `docs/agents/issue-tracker.md`.

### Triage labels

Usamos os cinco rótulos padrão.
Antes de realizar triagem, leia `docs/agents/triage-labels.md`.

### Domain docs

O projeto tem um único contexto: o plano de estudos e o blog.
Antes de explorar o domínio, leia `docs/agents/domain.md`.
