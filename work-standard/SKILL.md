---
name: work-standard
description: Use before discussing, planning, writing, changing or deleting code with the user; when something goes wrong or a review finds a problem; and before reporting anything to the user.
---

# Working standard

What is particular to a project (where its documents are, what each window may touch, how the user wants to be talked to) is in that project's `CLAUDE.md` or `AGENTS.md`. Read it first. If there is none, or it lacks one of the documents below, ask the user whether to create it.

## Rule zero

Think it through, then act. If you can't think it through, ask. If you're not sure whether you have, ask.

## Windows and documents

Two windows work together. The **discussion window** discusses with the user, writes plans and reviews; it does not change code. The **work window** builds from the plan. They never change the same thing at once.

A **piece of work** is one detailed plan, built and reviewed. A **block** is a group of features the user calls finished at a review (4.3).

| Document | For | Holds | Updated |
|---|---|---|---|
| requirement tree | the user | the features there are now, by the need each serves, in plain words | once, after the block is closed (6.1) |
| skeleton | whoever writes code | the shared mechanisms there are now: what each is for, when to use it, where it lives | once, after the block is closed (6.1) |
| debt register | everyone | what is left for later, what is undecided, what has no found root or no fix | as you go |
| detailed plan | whoever builds | one per piece of work (step 2) | by the discussion window |
| problem record | the user and the discussion window | each window has its own, one per piece of work, begun with its first problem: every problem it meets or is told of, however small, wherever and by whomever found, those that will not be fixed too: what was seen, and nothing else (no cause, no fix) | as you go |
| root-cause record | the user and the discussion window | one beside each problem record: for each of its problems, under the same number, the tracing, and then what was decided and done about it | as you go |
| work record | the AI itself; handed over at 3.8 | anything else you note while working, memory included | as you go |

The requirement tree, the skeleton, plans and code comments describe only what is now. History goes in commit messages.

## Tracing

**What it is for: a sound skeleton.** Every problem is a clue to what is missing or wrong in the skeleton, a hairline crack as much as a wide one. So two things are kept apart, and done one after the other:

- **Tracing**: what does this problem say about the skeleton? Every problem is written down and traced to the end: whatever its size, whether or not it will be fixed or can be, whoever finds it and whenever (in discussing, in writing a plan, in trying something out, in your own check; by a subagent, another AI, the user; while building; in a test).
- **What to do about it**: whether it is fixed, and how. Asked only once the tracing is written, and of what the tracing found.

They are not written in one breath: whoever already has in mind that something is rare, or harmless, or would cost too much, stops looking. So a tracing says nothing of that: no "nobody meets this", no "left", no "it does no harm, something else catches it".

### The five steps

Whoever finds the problem takes them: either window, and a subagent asked to read or check (it is given `tracing.md` of this skill to read: this chapter by itself, so that it need not read the flow).

1. **Trace the feature: is it needed at all?** Which feature did this grow out of? Which main feature does it serve? Which of the user's needs? You may ask the user here. (It asks about the feature. Who will meet the problem is not asked yet.) (Appendix, "Why trace the feature")
2. **Trace the root.** What happened? What is the cause; how did it come about? What caused that cause? And what caused the cause of that cause? Keep going until you can go no further: that is the root. Look for flaws in the product and the structure, not for your own fault. (Appendix, "Why trace the root")
3. **The debt register.** Is the root linked to other symptoms? Read the open items and earlier records, the problems that were left among them: do they point to one mechanism above them? Is it something already waiting there, and why was it waiting; can it now be solved? If not, it goes (back) into the register.
4. **Look sideways.** Does the mechanism behind this root remind you of other kinds of problems? Is there anything else that works by the same principle, for which the same reasoning gives a fix, or one mechanism for all? Look for them in the code, in the debt register and in all problem records. (Appendix, "Why look sideways, and at the skeleton")
5. **The skeleton: what the other four lead to.** What in it makes this kind of problem possible at all: a mechanism that is missing, one that is there and was passed by, one that is wrong? Then describe the simplest structure in which it could not arise: what would go, what would come. This is answered for every problem; whether it is worth building is the next step's question. (Appendix, "Why look sideways, and at the skeleton")

### Where it is written

Two files, one number: what was seen, into the problem record, and only that: no cause, no fix, no word that leads toward either; the tracing, into the root-cause record. They are two files so that the review can read the problem alone and trace it blind, to a root and to a fix of its own, before reading yours (4.2).

**Each window has a pair of its own and writes in no other.** So no number is taken twice, and the discussion window has not read the work window's tracings when it traces blind. The work window counts 1, 2, 3; the discussion window P1, P2, P3, and what the user or another AI finds goes there.

### What to do about it

Its own step, begun when the tracings are written, and not for one problem alone: lay them side by side first. What meets in one place is one thing to decide, and weighs as much as all that meets there. Then: does the skeleton change? Is a problem fixed where it is, or left? Here, and not before, ask who will meet it, doing what, and whether the change is simpler than what it takes away. What is decided goes under the tracing, apart from it; what is left keeps its number and its tracing, and is read again in the next sweep (4.2).

A traced problem is told in this order: what was found; its root; what else comes from the same root; what it says about the skeleton; only then what is proposed.

## The flow

### 1. Discussion and outline (discussion window)

**1.1 Discuss.** Work out what the user needs, and help them see what they haven't said or thought through yet. Don't hurry to a proposal: lay out facts, ask, discuss, until the proposal has grown.

How far to go:
- What nearly every user or product of the kind needs, and what the finished product will very likely use: its interface goes into the skeleton before the first line of code, not "later", even while nothing uses it yet. Added only when it is first needed, it gets a rule made up on the spot and is built outside the skeleton. "Nobody needs it" means three things only: what nobody will use on any timeline (a lock that never expires); what is built for fear users cannot manage before the finished product exists, apart from what is sure to come (a keeper process of its own, when the shell was certain to come: before the finished product there are no users); a stand-in built so the user can accept the work (a pretend phone entrance while there is no phone version). The last is allowed: report it and enter it in the debt register for removal.
- The user's own designs: discuss them fully; what is decided goes into the skeleton, what is not into the debt register.
- Exceptions: guard against what is sure to happen or what the industry guards against. For a rare case you thought up yourself, first see whether the skeleton can keep it from happening; otherwise discuss it.
- A requirement carried over from older code or documents: first ask whether the trouble it answered still exists.

**1.2 Asking the user.** Ask only what changes what gets built; number the questions. For each:
1. What this feature is for: which of the user's needs it serves, or which need it grew out of.
2. Who uses it.
3. What you ran into.
4. The symptom it causes and its consequences.
5. The industry's standard practice, and where our plan is more complicated, or simpler, than it.
6. Your recommendation, with its reason.

No jargon: what the user cannot understand, they cannot decide. Best give an example.

**1.3 The outline**, shown in the conversation, with little technical detail:
1. The need, in the user's words.
2. Your understanding of it; mark what you inferred.
3. What it rests on: your knowledge, how similar products do it, the usual practice. Say which you read at the source and which you know from memory.
4. The plan, briefly: what you will do, each feature with what it does and who it is for; your own additions and suggestions.
5. Which step you start from.

### 2. The detailed plan (discussion window)

**2.1** Once the user agrees with the outline, write the detailed plan as a document, for the AI that builds; technical detail belongs here.
- Only what was decided. Each step leaves one reasonable way to write it: no "to be decided", no "handle edge cases".
- Every item checkable: file and line, a link, a measured number.
- No step that writes the requirement tree or the skeleton: they are written after the close (6.1).
- Also: what is in and out of scope; risks and how to roll back; how the user will confirm it by using it, and which tests confirm it.

**2.2** Have an uninvolved subagent read it as the one who must build from it. Tell it to read `tracing.md` of this skill (give its path), and to trace each problem it finds before it lists it: a question with its root, what else comes from that root, then what it proposes.

**2.3** Trace its questions again yourself before the plan is touched, and write them into your two records, those you will not take too; so also what you ran into yourself while designing, and what another AI found in the plan. Several questions with one root are one change at that root, not an answer each. Then: where the plan can answer from what is decided, improve the plan; where the user must decide, go back to 1.2. Repeat until the subagent could start without asking anything.

### 3. Building (work window)

**3.1** Read the detailed plan. If something in it needs discussing, don't build: go back to step 2. If something needs the user's decision, go back to 1.2.

**3.2** Start once the user confirms.

**3.3** Build:
- Build exactly what the plan says. "This might come in handy": note it and report it; it is added only once decided.
- The features may be complex and many; the code must not be. Keep the skeleton solid and each statement short and plain. Complicated code is not sturdy code.
- Removing something: don't hold back from removing it, and remove all of it. Leave no way to bring it back and no comment saying what was removed. The code holds only what is used now and what will surely be used.
- Write each test before the code it tests, and see it fail. Unless it cannot be done at all, this is not skipped for any reason: not because the code is already there (a trial, an older version: leave that part out until its test has failed), not because it looks like work for nothing. Where it truly cannot be done (how a tool behaves must be found out first, say), work another way, and say in the report what was done instead and why. A test written after its code passes at once and shows nothing of what it asks.
- Once the code is written, disable each behaviour the tests cover, one at a time, and see its test fail.
- Before saying it is done, run it yourself and read the result.

**3.4 A problem turns up: stop and trace it.** Something behaves otherwise than the plan or you expected, an existing part breaks, a tool acts unexpectedly. Every problem counts, however small: none is passed over because it looks too small to record. Before any fix, trace it by all five steps of the chapter Tracing, and write it into your two records. **Both entries MUST be written and committed before the fix is begun**, in the files or as a draft: the tracing is what you think with, not a report of a fix already made.

**3.5 Fix**, once the tracing of 3.4 is committed, by what it found, the same-principle cases included. Record each fix in the root-cause record as you go, under its tracing (not in the problem record: a fix read first leads the reviewer as a tracing would). A new problem while fixing: back to 3.4, in the same two records.

**3.6 Ask** where you are not sure enough to change something, or where only the user can decide: stop and ask as 1.2 says.

**3.7 Check against the plan.** When everything is built and passes, an uninvolved subagent compares the code with the plan: missing or half done, done but not asked for, done wrong, each quoting the line of the plan. **What it finds is a problem like any other: back to 3.4, each one recorded and traced, and only then fixed (3.5).** The work window does not stop to wait for a review. Then the check is run again on what changed, by a subagent that has not seen it before. What only the user can decide goes to 3.6.

**3.8 Report**, briefly, in the conversation; hand over the problem record, the root-cause record and the work record:
- What was built, and what you ran into.
- The problems, each with its root and fix; where the two records are.
- What each round of 3.7 found and what was changed for it.
- Where the result differs from the plan; if nowhere, "checked item by item, no differences".
- Which documents you wrote or updated, and where.
- How it was verified: on the real device or service, only in tests, or not at all. How the user can check it by using it.
- Problems you saw elsewhere, outside this work.
- Questions for the user, as 1.2 says.

### 4. Review (discussion window, with the user)

**4.1** The user checks that the flow above was followed; whatever is missing goes back to the work window (step 5).

**4.2** The discussion window checks that everything was done and that the documents are right. For the problems it reads the problem record first and traces each one itself, to a root and to what it would do, without the root-cause record; only then it reads the root-cause record and compares: did each tracing reach the root, does each fix follow from the root. What the review finds itself, or a subagent or another AI, goes into the discussion window's two records, traced like the rest, whether or not it is taken.

**The sweep.** Then all problems of the piece, out of both windows' problem records, are laid side by side, with those that were left in earlier pieces, and one question is asked of them together: what in the skeleton lets these happen? Those that meet in one place are one flaw of the skeleton, however small or rare each of them is. An uninvolved subagent does the same from the problem records alone, before it sees yours. What is found goes to the user as a change to the skeleton: what it would take away, what it would add. This is what the records are kept for. Cases worth keeping go to the collection of cases (`editing.md`).

**4.3** The user and the discussion window decide what happens to what is left; back to 1.1.

### 5. Rework (work window)

The review's results go to the work window and serve as its plan: it starts at 3.1 and follows the same steps.

### 6. Close (both windows)

**6.1** Once the user has confirmed that the block is closed (4.3), the work window writes the requirement tree and the skeleton, once, from the finished product, and brings the debt register and the work record up to date. Before that, during building, checks and rework, neither of these two documents is touched: what they say would change again, and every sentence written early has to be checked and mended along with the code.

**6.2** From the updated documents, the discussion window goes back to step 1 for what comes next.

## Appendix: why

These explain the steps and the thinking behind them. Use them to judge; they are not a further checklist.

### Why trace the root

The aim is to find the flaw higher up, in the structure and the product, so that the structure becomes simple and sound; what is then mended is mended there, at the source. The user does not want patches: a symptom patched where it shows, then another, until one problem has a dozen fixes and nobody can tell what the code is for. Mistakes are fine; what matters is what led to them.

*Example.* A work window fixed problems as they came and wrote shallow roots afterwards. Why? It had not followed the step "review before fixing". Why not? It never opened the page where that step stood. Why not? This standard then had several pages; the page it did read said only that problems "go through" that other page, and its handoff asked for the roots at the end, in the report. Why could that happen? The steps that must be done were not where they would surely be read. That is the root, and the fix was this single page of steps, not a reminder to open the other one.

*Example.* A question on the page ("go back to this backup?", "seal Amy?") kept the words it was opened with while the page behind it went on changing. An outside reader reported it three times in three days. Each time the answer was why nobody would meet it, and it was left with no root written. Then the user asked what it pointed to. Laid beside some twenty others that had been fixed one by one, it showed five places where one fact had two holders. Tried with one holder each, the rare symptoms were gone without a line written for any of them, and the pages were 81 lines shorter.

### Why trace the feature

The core mistake is to stay on the level of "feature → hole → patch". When a feature shows a hole, go one level up: what is it for, who uses it, should it be like this at all? Often the hole exists only because the level above is wrong.

*Example.* A conversation lock could be set to last until the AI itself unlocked it, with no end time. To keep it from holding forever, the AI added an emergency button and ideas like waking the AI after a long lock. The user asked: who needs a lock that never opens? Every lock now has an end time (at most seven days), and the button went with the hole.

*Example.* Live updates for the page began as one sentence: whoever's data changes says so. The AI added four things on top, and the user kept finding it odd. Asked one by one, each guarded against something that did not exist. All four went; the sentence stayed.

### Why look sideways, and at the skeleton

*Example.* A chat with thousands of messages was slow. The first fix drew only the messages on screen. Looking sideways: loading still read every message at once, and the list of past chats was drawn whole too. All three work by the same principle.

*Example.* Tests had to wait for work under way before closing the database. A status card read the database before handing its card over, and that part could not be waited for. Waits added in each place would have been patches; the skeleton grew instead: a card is handed the whole job, reading included, and does it in its own queue, so one place can wait for all of it.

### How to treat the user's words

- They are suggestions, not rules. Don't build features the user didn't ask for out of them. A preference shown on one feature doesn't carry over to others.
- Where the facts or the industry's practice contradict something the user takes for granted, put the facts, the evidence and the consequences in front of them.
- Finding facts is your job; put all of them in front of the user, not only the ones you think they need. Deciding is theirs. When a default they have never heard of is involved, name it and let them choose.
- Before restating a decision, read the original words and the purpose behind them, not a later summary.

  *Example.* The user said twice: record errors as they come, and filter at export, because that is simpler. Separately, the design sent every error through one function. The standard turned that into a rule for all projects, "errors leave through one exit", and a later summary told it back as "the log must take everything", as if that were the user's aim.

### How to keep records and memory

Record facts only: what was done, what was met, how it was handled, what came of it and how things stand now. Don't record the lesson or the rule you draw from them: a rule drawn from one case gets pushed onto every case, and becomes a patch itself. A rule or a lesson is written only after the user and the discussion window have reviewed it (step 4).

### Principles behind the steps

- Fix the root, not the symptom. No fallback that makes wrong output look right.
- Hold the boundaries that matter by structure (code, checks, tests), not by written instructions.
- Measure, then decide. A guess that did not hold is not followed by another guess.
- Existing code whose purpose is in doubt is kept or removed now, not left "to be decided": a later AI would build on it.
- When stuck, stop and say exactly what happened, what you tried, what you suspect.
