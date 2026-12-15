# Issue tracker

Issues e especificações vivem no GitHub Issues de
`kvojps/kvojps.github.io`. Use o `gh` CLI; ele infere o repositório
pelo `git remote`.

## Convenções

- Criar: `gh issue create --title "..." --body-file <arquivo>`.
- Ler: `gh issue view <n> --json number,title,body,labels,comments`.
- Listar: `gh issue list --state open --label <rótulo>`.
- Comentar: `gh issue comment <n> --body "..."`.
- Rótulos: `gh issue edit <n> --add-label "..."` / `--remove-label "..."`.
- Fechar: comente a explicação, depois `gh issue close <n>`.
- Sub-issue: `gh api --method POST repos/kvojps/kvojps.github.io/issues/<pai>/sub_issues -F sub_issue_id=<id>`.
- Bloqueio (dependência nativa do GitHub):
  `gh api --method POST repos/kvojps/kvojps.github.io/issues/<bloqueado>/dependencies/blocked_by -F issue_id=<id>`.
- `<id>` é o **database id** da issue
  (`gh api repos/kvojps/kvojps.github.io/issues/<n> --jq .id`),
  nunca o `#número`.
- Bloqueios abertos:
  `gh api repos/kvojps/kvojps.github.io/issues/<n> --jq .issue_dependencies_summary.blocked_by`
  (0 = desbloqueado).

PRs externos não entram na triagem.

Quando uma skill pedir publicação no tracker, crie uma issue no GitHub.

## Wayfinder

- Mapa: uma issue com o rótulo `wayfinder:map`.
- Ticket: sub-issue do mapa com o rótulo `wayfinder:<tipo>`
  (`research`, `prototype`, `grilling`, `task`).
- Fronteira: sub-issues abertas, sem responsável e sem bloqueio aberto,
  na ordem do mapa:
  `gh api --paginate repos/kvojps/kvojps.github.io/issues/<mapa>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`.
- Reivindicar: `gh issue edit <n> --add-assignee @me`, antes de qualquer
  outro trabalho.
- Resolver: comente a resposta, feche a issue e adicione um ponteiro
  (resumo + link) em `## Decisions so far` no corpo do mapa.
