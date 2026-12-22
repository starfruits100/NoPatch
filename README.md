# NoPatch

A working standard for building software with AI, mainly for people who don't read code and judge by using the product (vibe coding). It sets out one flow (discuss, plan, build, review, close) across two windows, with every problem traced to its root before it is fixed.

- `work-standard/` — the skill. Each project keeps its own particulars (where its documents are, what each window may touch, how the user wants to be talked to) in its `CLAUDE.md`.
- `collected/` — cases met while working, not part of the skill; read at the review after each block of features.

## Install on a machine

```sh
git clone https://github.com/starfruits100/NoPatch.git ~/NoPatch
ln -s ~/NoPatch/work-standard ~/.claude/skills/work-standard
```

Update with `git -C ~/NoPatch pull`.
