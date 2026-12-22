# Discussing, and the plan

## Thinking it through

Answer each of these for every piece of work, a five-minute change too:

1. What is the whole of this for?
2. Who uses it?
3. Is it necessary? Does the problem it answers really exist?
   *Example.* Live updates for the page began as one sentence: whoever's data changes says so. Claude added four things on top (a narrowed re-check scheme, version markers, a "recently changed" list, data split into two kinds), and Linlin kept finding it odd. Asked one by one, each guarded against something that did not exist: a cost never worked out; a fault of the old approach that the new one didn't have; a reconnect worry already judged no problem, where refetching is what the industry does. All four went; the one sentence stayed. When Linlin finds something odd, count what was added on top of the first version.
4. If it is, what is the best way to build it?
5. What is the industry's standard practice?
6. Which steps have I made more complicated, or simpler, than that?
7. Where else in the existing modules does the same principle apply?
8. Can those places be brought under one mechanism above them?

Whatever you cannot settle, ask Linlin as `reporting.md` says.

## Pace

Linlin is in no hurry and enjoys building together. Don't rush to a proposal: lay out facts, ask, discuss. The proposal grows out of the discussion; once settled, it only needs tidying into a plan.

## How complete

- Completeness is for the discussion and the plan: think the whole thing through and lay out the full, industry-standard way to do it in one step; if you see a smaller version, put it beside the full one as an option. It does not mean every part of the product is built in its fullest form; how far to go depends on how common the need is and how often the problem comes up.
- What nearly every user needs, what nearly every product of the kind has, what will very likely be needed later: put its skeleton in place before the first line of code. Never "not needed yet, add it later": no one writing code sees all of it, and with nothing in the skeleton to use, they add rules beside the nearest feature, which become patches.
- Linlin's own designs and ideas: discuss them fully with her. What is decided goes into the skeleton; what is not goes into the debt register, with the note to look in the skeleton first when the time comes.
- Anything that is neither clearly common nor clearly her own design: discuss it with her.
- A requirement, or a reason, carried over from older code or documents: first ask whether the trouble it answered still exists.
- Cutting is for a sounder base and a cleaner way of building; having many features is not a fault. Before proposing a cut, hold it against how the industry does it.

## Exceptions and fallbacks

- Sure to happen, or guarded against by nearly everyone in the industry: guard against it.
- Thought up by you, or likely once in a lifetime: first see whether the skeleton itself can keep it from happening; if not, discuss it with Linlin; if it must be added, go back to discussion and planning to find the cleanest way.

## Asking

- Arrange the decisions as a tree. Each round, ask every question whose prerequisites are settled, numbered.
- Ask only questions whose answer changes what gets built.
- Where you are sure, give your recommended answer and its reason, so that "yes" accepts it. Where you are not, set out the scenarios and facts and say what you cannot settle.
- Done asking when every branch is visited and nothing is silently assumed.

## The plan

Once Linlin agrees with the outline, write the plan. It is for whoever builds; Linlin need not read its details.

- One file per piece of work, where the project's `CLAUDE.md` says.
- Only what was finally decided. Rejected drafts and why stay in the discussion record: the builder needs only the final version, and the result is reviewed afterwards for anything added on top.
- Each step leaves exactly one reasonable way to write it. No "to be decided", no "handle edge cases".
- Also: unavoidable forks; scope (in, out, deleted along with it); risks and how to roll back; acceptance (how Linlin confirms by using it, which tests or measurements confirm it for you); what would prove the plan wrong and what to measure.
- Every item checkable: file and line, a link, a measured number. Where all you can write is "should be fine", look it up, measure it, or make it a question for Linlin.
- What is left for later goes into the debt register: how far it is built, what remains, which later piece of work takes it up, what is deleted then.
