# orbit-support

<!-- agent-rules:tag-release -->
## Agent rules: releases

**Tags and releases**
- Every tag gets a GitHub release. Run `tag-release <version> --repo .` (try `--dry-run` first). It makes the annotated tag and the release together, with notes built from merged PRs and commits since the previous tag.
- Never push a bare tag: no `git push --tags`, `--follow-tags`, `git push origin <tag>` or `refs/tags/…`. Without `tag-release` (cloud runs), make both in one step with `gh release create <tag> --target <sha> --generate-notes`.
- The "Tag has a release" workflow fails when a tag has no published release. Tags that had none before the rule are listed in `.github/tag-release-baseline.txt`. Don't add to that list, and don't backfill old tags.

## Merging

- Merge only through the merge gate: `python3 ~/Projects/supa-skills/skills/codex-merge-gate/scripts/codex-merge-gate.py byMohamedali/orbit-support <pr>`. Never use `gh pr merge`, the GitHub button or the merge API. This applies to every PR: hotfixes, version bumps and pins too.
- Before it, a reviewer that did not write the code reads only the diff (`gh pr diff <pr> -R byMohamedali/orbit-support`). Fix what it finds, then record its verdict for head: `codex-merge-gate.py byMohamedali/orbit-support <pr> --record pass|fixed --sha <head>`. A pin-only or version-bump PR: check the diff is only the bump, then `--record pass`.
- Box or cloud worker (no ~/Projects/supa-skills): the same gate from a fresh clone, in place of any merge command: `{ gh repo clone byMohamedali/supa-skills /tmp/supa-skills -- -q --depth 1 || git -C /tmp/supa-skills pull -q --ff-only; } && python3 /tmp/supa-skills/skills/codex-merge-gate/scripts/codex-merge-gate.py byMohamedali/orbit-support <pr>` (add `--record pass|fixed --sha <head>` to record). If the clone or the gate fails, stop and report; never merge another way.
