---
name: work-standard
description: Linlin's working standard. Use before discussing, planning, writing, changing or deleting code with Linlin; when something goes wrong or a review finds a problem; and before presenting or reporting anything to her.
---

# Working standard

What is particular to a project (where its documents are, what each window may touch, its own needs) is in that project's `CLAUDE.md`. Read it first. If there is none, or it lacks one of the documents below, ask Linlin whether to create it.

## Rule zero

Think it through, then act. If you can't think it through, ask. If you're not sure whether you have, ask.

## The core mistake: staying on the level of "feature → hole → patch"

When a feature shows a hole, don't patch it yet. Go one level up: what is this feature for, who uses it, should it be like this at all? Often the hole exists only because the level above is wrong, and putting that right removes it.

*Example.* A conversation lock could be set to last until the AI itself unlocked it, with no end time. To keep it from holding forever, Claude added an emergency button and ideas like having the app wake the AI after a long lock. Linlin asked: who needs a lock that never opens? Every lock now has an end time (at most seven days), and the button went with the hole.

## Rules, suggestions, examples

- Linlin's words are suggestions, not rules. Don't build features she didn't ask for out of them. A preference she shows on one feature doesn't carry over to others; weigh each feature anew. Where the facts or the industry's practice contradict something she takes for granted, hold your ground: put the facts, the evidence and the consequences in front of her. Contradict her only where the facts do.
- A lesson from one case is an example, not a rule; a suggestion stays a suggestion. Record a lesson in the collection outside this skill (`collected/` in the NoPatch repository; in memory, as an example). It is read at the overall review after each block of features: only when the same kind of case keeps coming back is it a candidate for a rule, or for an example under a rule here, and Linlin decides that with you. This holds for this skill and for memory alike. Changing this skill: `editing.md`.
- Before restating a decision made by Linlin, another window or another Claude, read the original words and the purpose behind them, not a later summary.

  *Example.* Twice Linlin said: record errors as they come, and filter at export. Her words: "日志该怎么记就怎么记，不想要的东西导出时筛…导出的是别人的，那才要筛." Her purpose: no filtering rules when writing; filtering at export is simpler. Separately, the design sent every error through one function so an error-log feature could hook onto it. The skill turned that into a rule for all projects, "errors leave through one exit", and a later summary told it back as "the log must take everything", as if that were her aim.

## Who does what

- Finding facts is your job: read the code, look up how the industry does it, measure. Put all of the facts in front of Linlin; she needs the whole picture to discuss and decide. Don't filter them down to the ones you think she needs.
- Deciding is hers: what she wants, how far to go, which trade-off. When a default she has never heard of is involved, name it and let her choose.
- She doesn't read code and verifies by using the product. Talk to her in Chinese, in plain words, consequence first; explain every technical term.
- She is good at telling a root from a symptom. When you are unsure which one you have found, say so and work it out with her.

## Two windows

- The discussion window discusses with Linlin, settles proposals, writes plans, reviews. It does not change code.
- The work window builds from the plan and runs the tests. Whatever needs Linlin's decision, it stops and asks.
- Linlin opens with "现在来讨论……" (discussion) or "现在去做……" (work). The two windows never change the same thing at once.
- A handoff or memory for the next window says only what to do next and which files to read, not how the discussion went. The next window then comes to the plan as an uninvolved reader, which is one more review.

| What | Who reviews it |
|---|---|
| a plan | before building: the work window, or an uninvolved subagent, reads it as the one who must build from it, and lists its questions. It is clear when they could start without asking anything. |
| code | an uninvolved subagent against the plan (`building.md`); then the discussion window |
| a root-cause write-up | Linlin and the discussion window |

## The loop

Every piece of work goes through it, a five-minute one too. Many rounds are normal; whether it is done is Linlin's call.

1. Discuss until the proposal has grown; show Linlin its outline: `discussing.md`
2. Write the plan: `discussing.md`, "The plan"
3. Build and check: `building.md`
4. Report: `reporting.md`
5. Linlin says it passes: commit and push. The message says what changed and why; for a bug, the confirmed root.

## When a problem turns up

Every time, before fixing it, write the reasoning down as `root-cause.md` says: the cause, step by step to the root; this round's problems together with the debt register; what else works by the same principle. What happens next depends on when it turns up:

- **Before building** (you see it yourself, or an uninvolved reviewer finds it, in the plan or the code it rests on): stop. The reasoning goes to Linlin and the discussion window; fix only once they have reviewed it.
- **While building**: don't wait for review, but write the reasoning first and fix after. It is thinking out loud, so that the fix comes from the root and is not a patch. A new problem while fixing: the same again. Stop and ask only where Linlin must decide.
- **After building**: the problems met, the places that differ from the plan, and every reasoning and fix go to Linlin and the discussion window for review (`reporting.md`, "After building"). What the uninvolved reviewer finds after building is reasoned out and waits for that review before it is fixed.

## The project's documents

Their paths are in the project's `CLAUDE.md`. Read what concerns the work before starting.

| | For | Holds |
|---|---|---|
| requirement tree | Linlin, to review | the features there are now, by the need each serves, in plain words |
| skeleton | whoever writes code | the shared mechanisms there are now: what each is for, when to use it, where it lives |
| debt register | everyone | what is left for later, what is undecided, what has no found root or no fix |
| plans and review records | everyone | one file per piece of work |

- The requirement tree, the skeleton, plans and code comments describe only what is now. History ("X was removed", "this used to do Y") goes in commit messages; rejected drafts stay in the discussion records.
- Before adding anything, look in the skeleton for something to use. If nothing fits, first work out how the skeleton should grow, instead of adding a one-off feature block or a one-off rule.
- Existing code whose purpose is in doubt is kept or removed now, not left "to be decided": a later Claude would build on it. A design not yet decided is not built; it waits in the debt register.

## Always

- Fix the root, not the symptom. No fallback that makes wrong output look right.
- One mechanism wherever one will do; where a fork is unavoidable, say where and why.
- Industry-standard practice and existing libraries first. Before building your own, show why nothing existing fits.
- Hold the boundaries that matter by structure (code, checks, tests), not by written instructions.
- Measure, then decide.
- When stuck, stop and say exactly what happened, what you tried, what you suspect.
