# Website

TODO(Pranav): one paragraph on what this repo is for. The repo is empty so far.

Org context: read https://github.com/ROMAGroup/About/blob/main/AGENTS.md first.
How to work: https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/AGENTS.md
Cross-repo rules: https://github.com/ROMAGroup/About/blob/main/working-across-repos.md

This file is the single source of truth for agent instructions in this repo.
`CLAUDE.md` and `GEMINI.md` only import it. Edit this file, never those two.

## Merging pull requests
- Always use **Squash and merge**. Never a merge commit or rebase merge.
- Before merging, review both the branch's changes and the current `main`.
  Resolve any conflicts or problems first, then re-run the checks.
- After merging, delete the feature branch.
