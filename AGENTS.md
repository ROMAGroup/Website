# Website

TODO(lead): one paragraph on what this repo is for. The repo is empty so far.

Org context: read https://github.com/ROMAGroup/About/blob/main/AGENTS.md first.
How to work: https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/AGENTS.md
Cross-repo rules: https://github.com/ROMAGroup/About/blob/main/working-across-repos.md
Every PR: run Rivet's change passport first ([rivet.md](https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/standards/rivet.md)), then
review it with a fresh subagent, record the verdict and merge with the handbook's
`tools/merge_pr.py` ([review-before-merge.md](https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/standards/review-before-merge.md)).

This file is the single source of truth for agent instructions in this repo.
`CLAUDE.md` and `GEMINI.md` only import it. Edit this file, never those two.
