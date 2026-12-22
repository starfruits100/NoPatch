# Collected

Problems met while working, kept for the overall review after each block of features. Not part of the skill and not rules: at the review, the discussion window looks for kinds that keep coming back and decides with Linlin what, if anything, becomes a rule or an example under one.

Each entry: what happened and why it was wrong; where it is recorded in full, when there is such a record. The tag in italics is the rule it seems nearest to.

## One question asked in two places

*One mechanism (`SKILL.md`)*

Which actions need the password again was decided twice: once on the server, once in the page. A plan changed only the server's list; on a phone, adopting a digital life would still have asked for the password. It was caught while reading the page code.

## A broken file taken for a missing one

*No fallback that makes wrong output look right (`SKILL.md`)*

The old version treated a broken configuration file as if there were none and opened first-time setup; the user would think all data was gone. Now a missing file means setup, and a broken one means stop and say which line is broken.

## Translation by matching sentences

*Fix the root (`SKILL.md`)*

The old version used English sentences as translation keys and translated the server's free text by matching strings; changing one word lost the translation. The server now sends codes and parameters, and the page translates those.

## Waiting for one thing, measuring another

*Tests (`building.md`)*

A test waited for a list to grow by a row, then checked that another field said "added". The row and "added" arrive by two different messages, and which comes first is not guaranteed: on a fast machine the order held, on a slower one it did not. The test now waits for the thing it measures.

## Tests that broke when nothing was wrong

*Tests (`building.md`)*

When the pages began to be bundled, four kinds of old test failed while the features worked: one changed a comment in a page file (bundling strips comments), one expected the health page as the first menu item, one looked for a feature's name in its entry file (bundling moved it to a shared file), one expected seven menu items. Each was fixed on its own. All four were watching an incidental detail instead of the behaviour they were meant to guard.

## The step that was one pointer away

*When a problem turns up (`SKILL.md`)*

On 2026-12-22 the work window read the skill's main page and `building.md`, which said only that findings "go through `root-cause.md`". It never opened that page, where "review before fixing" was written, so it fixed problems as they came and wrote shallow roots afterwards. The handoff from the discussion window also said "report the problems with their roots" at the end, matching the project's earlier habit of fixing during building. Both the examples moved under their rules and the three-phase rule written into `SKILL.md` came from this: what must be done should sit where it is sure to be read, and a handoff should not restate the steps in its own words.
