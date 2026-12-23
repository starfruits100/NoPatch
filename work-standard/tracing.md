# Tracing a problem

For whoever is asked to read, check or fix something and finds a problem: something behaves otherwise than expected, a part breaks, a review finds a fault, a plan cannot be built from. Trace each problem by these five steps before anything is changed or proposed for it.

1. **Trace the feature: is it needed at all?** Which feature did this grow out of? Which main feature does it serve? Which of the user's needs? You may ask the user here. (Below, "Why trace the feature")
2. **Trace the root.** What happened? What is the cause; how did it come about? What caused that cause? And what caused the cause of that cause? Keep going until you can go no further: that is the root. Look for flaws in the product and the structure, not for your own fault. (Below, "Why trace the root")
3. **The debt register.** Is the root linked to other symptoms? Read the open items and earlier records: do they point to one mechanism above them? Is it something already waiting there, and why was it waiting; can it now be solved? If not, it goes (back) into the register.
4. **Look sideways.** Does the mechanism behind this root remind you of other kinds of problems? Is there anything else that works by the same principle, for which the same reasoning gives a fix, or one mechanism for all? Look for them in the code. (Below, "Why look sideways, and at the skeleton")
5. **The skeleton.** Does the skeleton already have something for this root? If the skeleton is what is missing, how should it grow? (Below, "Why look sideways, and at the skeleton")

A traced problem is told in this order: what was found; its root; what else comes from the same root; only then what is proposed.

## Why trace the root

The aim is to find the flaw higher up, in the structure and the product, and mend it at the source, so that the structure stays simple and sound. The user does not want patches: a symptom patched where it shows, then another, until one problem has a dozen fixes and nobody can tell what the code is for. Mistakes are fine; what matters is what led to them.

*Example.* A work window fixed problems as they came and wrote shallow roots afterwards. Why? It had not followed the step "review before fixing". Why not? It never opened the page where that step stood. Why not? This standard then had several pages; the page it did read said only that problems "go through" that other page, and its handoff asked for the roots at the end, in the report. Why could that happen? The steps that must be done were not where they would surely be read. That is the root, and the fix was this single page of steps, not a reminder to open the other one.

## Why trace the feature

The core mistake is to stay on the level of "feature → hole → patch". When a feature shows a hole, go one level up: what is it for, who uses it, should it be like this at all? Often the hole exists only because the level above is wrong.

*Example.* A conversation lock could be set to last until the AI itself unlocked it, with no end time. To keep it from holding forever, the AI added an emergency button and ideas like waking the AI after a long lock. The user asked: who needs a lock that never opens? Every lock now has an end time (at most seven days), and the button went with the hole.

*Example.* Live updates for the page began as one sentence: whoever's data changes says so. The AI added four things on top, and the user kept finding it odd. Asked one by one, each guarded against something that did not exist. All four went; the sentence stayed.

## Why look sideways, and at the skeleton

*Example.* A chat with thousands of messages was slow. The first fix drew only the messages on screen. Looking sideways: loading still read every message at once, and the list of past chats was drawn whole too. All three work by the same principle.

*Example.* Tests had to wait for work under way before closing the database. A status card read the database before handing its card over, and that part could not be waited for. Waits added in each place would have been patches; the skeleton grew instead: a card is handed the whole job, reading included, and does it in its own queue, so one place can wait for all of it.
