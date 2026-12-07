# Rules index

A quick map of every rule and when it applies.

| Rule | Scope | What it covers |
|---|---|---|
| [aip-global-git](aip-global-git.md) | global | Conventional Commits, branches, safe integration |
| [aip-global-documentation](aip-global-documentation.md) | global | README, ADRs, writing style |
| [aip-scoped-typescript](aip-scoped-typescript.md) | typescript | strict TypeScript, explicit types |
| [aip-scoped-bash](aip-scoped-bash.md) | bash | safe, predictable shell scripts |

## How rules stack

1. Global: always.
2. Scoped: only when the project matches.
3. Repo: the project's own rules win over both.

## Where a rule comes from

A rule file that comes from an ADR, or that changes a rule of a more general level (repo over scoped or global, scoped over global), says so at the end of its `Context`: one line per link, each starting with one of these verbs.

| Verb | Means | Ends with |
|---|---|---|
| `Decided in` | An ADR decided it | nothing: it covers the whole file |
| `Relaxes` | The rule is less strict than the more general one | the rule that does it, after a colon |
| `Tightens` | The rule is stricter than the more general one | the rule that does it, after a colon |
| `Replaces` | The rule does something else where the general one applies | the rule that does it, after a colon |

```markdown
- Decided in [ADR 0001](../../docs/adrs/0001-trunk-based-development.md)
- Replaces [aip-global-git.rebase-ff](https://github.com/rebecamendez/ai-principles/blob/main/principles/rules/aip-global-git.md): `repo-git.squash-only`
```

- A rule that only adds to a more general one needs no line: precedence already says the specific one wins.
- Link a global or scoped rule by its id, to its file: a relative path inside this repo, a GitHub URL from another project.
- Many files can point to the same ADR. The link goes only from the rule to the ADR, so search for the ADR's link to find its rules.
- A file with an ADR does not explain the why in its `Context`: the ADR does. A file with none keeps a short one.
- Links to docs go before the list, in their own sentence: `See [doc](...).`
