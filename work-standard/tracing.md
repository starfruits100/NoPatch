# Tracing a problem

For whoever is asked to read, check or fix something and finds a problem: something behaves otherwise than expected, a part breaks, a review finds a fault, a plan cannot be built from.

**What it is for: a sound skeleton.** Every problem is a clue to what is missing or wrong in the skeleton, a hairline crack as much as a wide one. So two things are kept apart, and done one after the other:

- **Tracing**: what does this problem say about the skeleton? Every problem is written down and traced to the end: whatever its size, whether or not it will be fixed or can be, whoever finds it and whenever (in discussing, in writing a plan, in trying something out, in your own check; by a subagent, another AI, the user; while building; in a test).
- **What to do about it**: whether it is fixed, and how. Asked only once the tracing is written, and of what the tracing found.

They are not written in one breath: whoever already has in mind that something is rare, or harmless, or would cost too much, stops looking. So a tracing says nothing of that: no "nobody meets this", no "left", no "it does no harm, something else catches it".

## The five steps

1. **Trace the feature: is it needed at all?** Which feature did this grow out of? Which main feature does it serve? Which of the user's needs? You may ask the user here. (It asks about the feature. Who will meet the problem is not asked yet.) (Below, "Why trace the feature")
2. **Trace the root.** What happened? What is the cause; how did it come about? What caused that cause? And what caused the cause of that cause? Keep going until you can go no further: that is the root. Look for flaws in the product and the structure, not for your own fault. (Below, "Why trace the root")
3. **The debt register.** Is the root linked to other symptoms? Read the open items and earlier records, the problems that were left among them: do they point to one mechanism above them? Is it something already waiting there, and why was it waiting; can it now be solved? If not, it goes (back) into the register.
4. **Look sideways.** Does the mechanism behind this root remind you of other kinds of problems? Is there anything else that works by the same principle, for which the same reasoning gives a fix, or one mechanism for all? Look for them in the code, in the debt register and in all problem records. (Below, "Why look sideways, and at the skeleton")
5. **The skeleton: what the other four lead to.** What in it makes this kind of problem possible at all: a mechanism that is missing, one that is there and was passed by, one that is wrong? Then describe the simplest structure in which it could not arise: what would go, what would come. This is answered for every problem; whether it is worth building is the next step's question. (Below, "Why look sideways, and at the skeleton")

## Where it is written

Two files, one number: what was seen, into the problem record, and only that: no cause, no fix, no word that leads toward either; the tracing, into the root-cause record. They are two files so that the review can read the problem alone and trace it blind, to a root and to a fix of its own, before reading yours.

When you only report: first every problem with its tracing, those too that you would leave; then, under a heading of its own, what you would do.

## What to do about it

Its own step, begun when the tracings are written, and not for one problem alone: lay them side by side first. What meets in one place is one thing to decide, and weighs as much as all that meets there. Then: does the skeleton change? Is a problem fixed where it is, or left? Here, and not before, ask who will meet it, doing what, and whether the change is simpler than what it takes away. What is decided goes under the tracing, apart from it; what is left keeps its number and its tracing, and is read again at the next review.

A traced problem is told in this order: what was found; its root; what else comes from the same root; what it says about the skeleton; only then what is proposed.

## Why trace the root

The aim is to find the flaw higher up, in the structure and the product, so that the structure becomes simple and sound; what is then mended is mended there, at the source. The user does not want patches: a symptom patched where it shows, then another, until one problem has a dozen fixes and nobody can tell what the code is for. Mistakes are fine; what matters is what led to them.

*Example.* A work window fixed problems as they came and wrote shallow roots afterwards. Why? It had not followed the step "review before fixing". Why not? It never opened the page where that step stood. Why not? This standard then had several pages; the page it did read said only that problems "go through" that other page, and its handoff asked for the roots at the end, in the report. Why could that happen? The steps that must be done were not where they would surely be read. That is the root, and the fix was this single page of steps, not a reminder to open the other one.

*Example.* A question on the page ("go back to this backup?", "seal Amy?") kept the words it was opened with while the page behind it went on changing. An outside reader reported it three times in three days. Each time the answer was why nobody would meet it, and it was left with no root written. Then the user asked what it pointed to. Laid beside some twenty others that had been fixed one by one, it showed five places where one fact had two holders. Tried with one holder each, the rare symptoms were gone without a line written for any of them, and the pages were 81 lines shorter.

## Why trace the feature

The core mistake is to stay on the level of "feature → hole → patch". When a feature shows a hole, go one level up: what is it for, who uses it, should it be like this at all? Often the hole exists only because the level above is wrong.

*Example.* A conversation lock could be set to last until the AI itself unlocked it, with no end time. To keep it from holding forever, the AI added an emergency button and ideas like waking the AI after a long lock. The user asked: who needs a lock that never opens? Every lock now has an end time (at most seven days), and the button went with the hole.

*Example.* Live updates for the page began as one sentence: whoever's data changes says so. The AI added four things on top, and the user kept finding it odd. Asked one by one, each guarded against something that did not exist. All four went; the sentence stayed.

## Why look sideways, and at the skeleton

*Example.* A chat with thousands of messages was slow. The first fix drew only the messages on screen. Looking sideways: loading still read every message at once, and the list of past chats was drawn whole too. All three work by the same principle.

*Example.* Tests had to wait for work under way before closing the database. A status card read the database before handing its card over, and that part could not be waited for. Waits added in each place would have been patches; the skeleton grew instead: a card is handed the whole job, reading included, and does it in its own queue, so one place can wait for all of it.
