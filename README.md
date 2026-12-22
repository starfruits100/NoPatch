# NoPatch

Linlin's working standard for Claude, used in every project.

- `work-standard/` — the skill. Each project keeps its own particulars (paths, what each window may touch, its own needs) in its `CLAUDE.md`.
- `collected/` — problems met while working, not part of the skill; read at the overall review after each block of features.

## Install on a machine

```sh
git clone https://github.com/starfruits100/NoPatch.git ~/NoPatch
ln -s ~/NoPatch/work-standard ~/.claude/skills/work-standard
```

Update with `git -C ~/NoPatch pull`.
