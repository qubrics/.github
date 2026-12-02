# Organisation profile and community defaults

Tracks [qubrics/qubrics#1522](https://github.com/qubrics/qubrics/issues/1522).

- Red at `a81463db`. The issue's `git grep -n -i -e sendmux -e 'email api' -e 'email inbox' origin/main -- . ':!evidence'` found old names and descriptions in both READMEs and the community defaults.
- Green on the staged changes. `git grep --cached -n -i -e sendmux -e 'email api' -e 'email inbox' -- . ':!evidence'` returns only `profile/README.md:46`, the existing npm MCP package row reserved for [#1537](https://github.com/qubrics/qubrics/issues/1537).
- GitHub's Markdown renderer accepted both READMEs. The website, documentation, dashboard and myagent.mx returned HTTP 200. The npm and PyPI registry APIs confirmed the package names in the issue form.
- `profile/qubrics-emblem.png` matches the Qubrics brand source byte for byte. `yamllint --strict .github FUNDING.yml .yamllint.yml` and `git diff --check` passed.
- The READMEs went through a fresh-reader critique, one humanize pass and a protected-set check. Record the operator's copy approval on #1522 before merge.

After merge, check the rendered organisation profile and the default community files on `main`. Revert the PR if the published copy needs to be rolled back.
