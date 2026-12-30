# agent-skills

Source-controlled [Claude Code](https://claude.com/claude-code) skills.

| Skill | What it does |
|---|---|
| [`review-with-me`](review-with-me/SKILL.md) | Walks you through a change as if presenting it in a live review, then takes your questions. |
| [`cleanup`](cleanup/SKILL.md) | Post-merge tidy-up: prunes dead branches and leftover files, then corrects any documentation the work has left misleading. |
| [`implement-frontier`](implement-frontier/SKILL.md) | Builds every ready ticket, or one spec's tickets, in parallel with builder agents, reviews each branch before its PR/MR is opened, then follows the frontier as you merge. |
| [`walk-me-through`](walk-me-through/SKILL.md) | Guides you through a multi-step task: a roadmap first, then one step at a time at your pace. |

All but `walk-me-through` set `disable-model-invocation: true`, so Claude never reaches for one on its own — they run only when you type `/review-with-me`, `/cleanup` or `/implement-frontier`. `walk-me-through` also loads by itself when you say something like "walk me through" or "show me how to".

`review-with-me` resolves what to review in order: a PR/MR you named, the open PR/MR for the current branch, then the branch diff against the default branch. It uses whichever CLI matches the remote — `gh` for GitHub, `glab` for GitLab.

`cleanup` runs at the other end of that workflow, once the PR/MR is merged in the browser. Branch deletion is deliberately conservative — it uses `git branch -d` and lets it refuse — and documentation edits always stop for approval before being committed.

`implement-frontier` coordinates other skills, so it needs [Paradev](https://paradev.com) with its `paradev:orchestrate` skill, the `mattpocock-skills` plugin (`tdd`, `pr`, `code-review`), and a repo set up with `/setup-matt-pocock-skills`. It never merges: you do, and it asks before starting whatever that unblocks. Give it a spec number to stay within that spec's tickets: once they have all merged, it reviews the combined work against the spec, then closes the spec when you confirm.

## Install

Claude Code discovers personal skills in `~/.claude/skills/`. Symlink them so edits stay under version control:

```sh
git clone git@github.com:dantebarr/agent-skills.git ~/workspace/agent-skills
ln -s ~/workspace/agent-skills/review-with-me ~/.claude/skills/review-with-me
ln -s ~/workspace/agent-skills/cleanup        ~/.claude/skills/cleanup
ln -s ~/workspace/agent-skills/implement-frontier ~/.claude/skills/implement-frontier
ln -s ~/workspace/agent-skills/walk-me-through ~/.claude/skills/walk-me-through
```

Start Claude Code and type `/` — `review-with-me`, `cleanup`, `implement-frontier` and `walk-me-through` should appear in the list.

## Editing

Each skill is built around a `SKILL.md`: YAML frontmatter (`name`, `description`) followed by the instructions. The `description` is what Claude matches against to decide whether to load the skill, so it carries the trigger phrasing — keep it specific when editing. A skill meant to be run only by hand also sets `disable-model-invocation: true`.

Skills may carry supporting files next to `SKILL.md` — references read on demand, `examples/`, `scripts/`, `assets/` — linked by relative path from `SKILL.md`.

## License

[MIT](LICENSE).
