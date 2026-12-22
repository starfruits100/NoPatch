# Finding the root

**When**: every problem, however small: before, while and after building. When the reasoning must wait for review before the fix, and when it need not: `SKILL.md`, "When a problem turns up".

**Why**: to find the flaw higher up, in the structure and the product, and mend it at the source, so the structure stays simple and sound. Not to patch each symptom where it shows, until one problem has a dozen fixes.

Look for what in the structure and the product let it happen, not for your own fault. Mistakes are fine; what matters is what led to them.

## The reasoning

For each problem, write in the work's review record:

1. What happened?
2. How did it happen; what is the cause?
3. What caused that cause? And that? Keep going until there is nothing further to ask: that is the root.
4. Put all of this round's problems together with those in the debt register: do they point to one mechanism?
5. Look sideways: what else works by the same principle?
   *Example.* A chat with thousands of messages was slow. The first fix drew only the messages on screen, but loading still took everything at once, and the list of past chats was drawn whole too. All of these work by one principle and should have been looked at together.
6. Given the root and the mechanism above it, how you mean to fix it. Here go back through "Thinking it through" in `discussing.md`.

## Review, then fix

1. Where it must wait for review (`SKILL.md`, "When a problem turns up"), Linlin and the discussion window review the reasoning and advise; fix only once all of it is settled.
2. A new problem while fixing: the same again, until this part has no problems left.
3. No root found, or no fix possible: say so plainly and enter it in the debt register; Linlin decides whether the feature goes or the bug stays to be watched. Revert every trial change. When later problems come up, hold them against the register for anything alike.
4. Wanting a guard on top of the root fix: propose it; Linlin decides.

## Investigating

1. Reproduce first: a test, a script or steps on the real device that make it fail reliably. Only then look for causes. If you can't reproduce it, stop and say what you tried and what you need from Linlin.
2. Use the real thing: the real service, the real database, Linlin's raw output.
3. A guess that did not hold is not followed by another guess: measure.
4. Three fixes in a row that didn't hold: stop, question the architecture itself, and discuss it with Linlin.
