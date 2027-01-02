# Collected

Problems met while working, kept for the overall review after each block of features. Not part of the skill and not rules: at the review, the discussion window looks for kinds that keep coming back and decides with the user what, if anything, becomes a rule or an example under one.

Each entry holds facts only: what was done, what was met, how it was handled, how things stand now; where it is recorded in full, when there is such a record. The tag in italics is the rule it seems nearest to.

## One question asked in two places

*One mechanism (appendix)*

Which actions need the password again was decided twice: once on the server, once in the page. A plan changed only the server's list; on a phone, adopting a digital life would still have asked for the password. It was caught while reading the page code.

## A broken file taken for a missing one

*No fallback that makes wrong output look right (appendix)*

The old version treated a broken configuration file as if there were none and opened first-time setup; the user would think all data was gone. Now a missing file means setup, and a broken one means stop and say which line is broken.

## Translation by matching sentences

*Fix the root (appendix)*

The old version used English sentences as translation keys and translated the server's free text by matching strings; changing one word lost the translation. The server now sends codes and parameters, and the page translates those.

## Waiting for one thing, measuring another

*Tests (step 3.3)*

A test waited for a list to grow by a row, then checked that another field said "added". The row and "added" arrive by two different messages, and which comes first is not guaranteed: on a fast machine the order held, on a slower one it did not. The test now waits for the thing it measures.

## Tests that broke when nothing was wrong

*Tests (step 3.3)*

When the pages began to be bundled, four kinds of old test failed while the features worked: one changed a comment in a page file (bundling strips comments), one expected the health page as the first menu item, one looked for a feature's name in its entry file (bundling moved it to a shared file), one expected seven menu items. Each was fixed on its own. All four were watching an incidental detail instead of the behaviour they were meant to guard.

## The step that was one pointer away

*Tracing (step 3.4)*

On 2026-12-22 a work window fixed problems as they came and wrote shallow roots afterwards: the page holding "review before fixing" was one pointer away and never opened, and its handoff restated the steps in other words. Now in the appendix as the example under "Why trace the root"; it is why the standard became one flow on one page.

## Assumed how a tool behaves

*Building (step 3.3)*

Section 45 of DigitalHome, 2026-12-22. Two tests written to fail first passed on the old code: the work window expected a closed database pool to fail at once (it hangs) and a read to take no time. It rewrote a folder walk believing Node's recursive `readdirSync` does not follow links (it does, Node 24). It reported "the clock tests hang"; its own time limits had stopped them. In batch 4 b, problem 1: code written before its test. Four cases in two batches. Recorded in `docs/plans/2026-12-18-e-problems-and-roots.md`, problems 5, 9, 11. Linlin: decide at the block's overall review.

## Readers' questions answered one by one

*The detailed plan (steps 2.2, 2.3); Tracing*

DigitalHome, 2026-12-24, the plan for block 2's supplement. Uninvolved readers read it six times; each listed its questions without their roots, and the discussion window answered each in the text. The questions fell from about 35 to 3, while the section they were mostly about grew to 2.4 times its length, and each reading found new questions beside the answers to the last. The work window, asked to review the plan before building, named three things as not mended at the root; the discussion window then traced all the questions and found four roots under them. The plan was written anew on those four; three readers of the new one brought 6, 6 and 4 questions, one or none of them a hole in the design. The user then had steps 2.2 and 2.3 say that the reader traces what it finds and the discussion window traces again, and the five steps of tracing became a chapter of their own that a subagent is told to read.

## Parts too large to test first

*Building (step 3.3); the detailed plan (step 2.1)*

DigitalHome, 2026-12-24, supplement 1 of block 2. The plan had eight parts of work; for six of them the code was written before its tests had been seen to fail, and the record said so without a reason. Asked at the review, the work window answered: the parts were large, their tests ran through new methods of the sample feature that did not exist until the new code did, so the tests could not run at first; it could have cut the parts into small steps and did not. Its suggestion: plans cut large parts small enough that each step can be seen to fail first. What stood in for it: 117 rules switched off one at a time, all noticed, twelve of them only after tests were added. The plan of the second rework orders its work in small steps for this reason. Not yet decided with the user whether anything changes in the standard.

## Tests written after their code (2026-12-26, DigitalHome, Rust core piece 1a)

- The plan gave nine steps, each with its tests to be written first and seen to fail. For steps 1 to 4 that was done. For steps 5 to 7 the builder took the trial's finished store whole, cut it into files by a script, and wrote the tests against it; they passed at once. Nothing in the code forced this (a reader of the plan had cut the trial down to step 5 and it built); the builder judged the cutting to be work for nothing, did not ask, and wrote it down afterwards. The skill then said "write each test first and see it fail, wherever you can".
- Afterwards each rule was switched off and its test seen to fail (120 rules, then 150). Three rounds of checks by uninvolved subagents still found tests that passed although their sentence was untrue: a refusal asked for as "it failed" where SQLite refuses for a reason of its own; a promise about one moment tested by the clock; cases of the trial lost when its tests were written anew from the plan's sentences; a table of cases that named subjects and read as held.
- The builder's tracing: switching a rule off asks from the code's side (is this line held?), not from the sentence's side (is every owner, every door, every "and" held?); a test written before its code shows what it asks by failing.
- Two things remained even with the test first: a test seen to fail held only one of three parts of its sentence; a sentence of the kind "does not end the wrong one" could not fail before its code at all.
- Linlin, 2026-12-26: "需要把先写测试后写代码那条硬规则改回来，把'尽量'改成必须，即除非实际情况确实不支持，否则不得跳过". The step 3.3 was changed that day. For the next two pieces the plans ask for the tests in a commit of their own before the code, and for each part of each sentence to be broken once.
- The third time a part came in larger than its tests (see "Parts too large to test first").

## A boundary held against more and more, and nobody asked against whom (2026-12-26, DigitalHome, Rust core 1a, rework 4)

- Decided that day: a feature reads its own tables and the core's content, not another feature's. The reason given was dependence: one feature's change of its table should not break another unseen.
- The work window built it (one line in the bounds) and, under the flow as changed the same day (a check's findings are mended without waiting for a review), ran five checks in forty minutes. Each checker looked for ways around: a full-text table laid over another's table; SQLite's own measure of the file (`dbstat`); the account of steps; pragmas read like tables; a statement kept prepared from a step; a function that checks a kind of table nobody can make (`rtreecheck`); the connection's counters. Each was recorded and traced, most were closed, two were said as they are. Two mends opened new ways that the next check found (a text looked through refused every JSON path; a leave given "while a statement runs" let pragmas through).
- The work window's own tracing: one question (whose is this name) was answered in five places; a leave was written from the case that had been refused, not from what the rightful asker needs.
- What the discussion window's blind tracing had and the record had not: the first step of tracing (is it needed, for whom) was answered for the rule and not for each way around. The plan says a feature is trusted code of the build and may open any file by the standard library; several of the ways closed are reached only by code written on purpose (the record says so of two). Whether the boundary is held against mistake and convenience or against intent was not put to the user.
- How it stands: what was built is small (about a hundred lines), tested, and kept.


## Something moved behind its completion sign, and what had rested on that sign (2026-12-26, DigitalHome, Rust core piece 1b and its two reworks)

*Building (steps 3.4, 3.5: look sideways); review (4.2)*

- A rework moved one write ("this session was last used") from "awaited before the page is greeted" to "sent off beside it": nobody needs the wait. The greeting had been, without anybody saying so, the sign that nothing was under way.
- Four tests had rested on that, and they were found one at a time, by four different lookers: a test whose own request wrote the row it then looked at (an uninvolved check); a test of "idle" that was no longer idle (the next check); a test that pictures the data folder behind a greeting and compares it later (the outside reviewer, on another system); a test that stops behind a greeting and asks for no warning in the log (the work window, on reading the next plan).
- Each look sideways asked a narrower question than the root: "who could have written this row", then "what else takes a greeting for a quiet moment" answered by one probe: the write slowed by 30 ms, all tests run, all passed. The third test fails with 1 to 6 ms and passes with 30, which lands behind both pictures; the fourth fails when the write begins late and not when it is slow in its middle. The discussion window took "all pass with the write slowed" as it stood in one review, and in the next looked at the tests that read files and not at those that read the log.
- What held in the end: the helper every stop test begins with waits until nothing is under way; and the tests were read, each for what it takes for granted at its first step, instead of probed.
- Beside it, from the same piece: a test loosened because its line "is not sure to come" lost the only place one rule was asked (an uninvolved check found that the rule could be taken out and every test passed); and a design that hung a log level on a failure code without reading where that code is given (it was given to two outcomes, one of them a write thrown away).

## A command made cleaner and cleaner, and nobody asked for whom (2026-12-26, DigitalHome, Rust core piece 1c)

*Tracing (step 1: is it needed); review (4.2)*

- Wanted: when a feature is taken out of the build during development, a command removes what it left in a data folder (`linked forget`). Built, small, tested.
- Then, over a day, each step following from the last: a reader noticed that a dropped table's bytes stay in the file; the discussion window proposed rewriting the file after forgetting (not tried: the work window found it renumbers rows under another feature's search index); then a setting that erases on delete (tried by three parties, measured, its promise narrowed twice as trials showed what it does not reach); an outside reviewer made a foreign file of the same name by hand and showed the command deleting from it, and the discussion window designed an id in the file's header for it (tried) and extended the check to every start.
- Three parties reviewed each other throughout, on "is it done right". Nobody went back to "for whom".
- The user did, in five questions: is the command only for whoever builds the product; do they back up while building; is there user data in what they build on; does a user's backup change when a release drops a feature; and is this the same as third-party plugins, where isolation was the answer. The answers: yes; no; no; a dropped feature's tables stay whole in a user's file (a start never removes), so freed bytes are not the question; yes (a plugin's data in a file of its own is removed by removing the file).
- Decided: neither addition is built; the command stays as it was.
- The second time in this piece of work: see "A boundary held against more and more, and nobody asked against whom". Both times the user stopped it on a feeling ("总感觉为了它加了很多东西了", "我感觉我们又进入了过度设计的阶段") before anybody had named the reason.

## The requirement tree and the skeleton written in the middle of the work, and fixes taken to be older than their tracings (2026-12-27, DigitalHome, Rust core piece 3, stage 1 and its rework)

*The detailed plan (2.1); building (3.4, 3.5); close (6.1)*

- The standard said that the two documents are updated at the close of a block. The discussion window's plan nevertheless had a step for them at the end of each of its two stages, and the work window followed the plan.
- They were written at the end of stage 1. Of the 41 problems recorded in the stage and its rework, 17 were about sentences of these two documents, with nothing wrong in the product. Several came from the mend of an earlier one: the sentence on `open.html` was mended for 23, then for 32, then for 38.
- The discussion window's review proposed plainer sentences for the tree, again to be written before the close.
- In the same piece the user had asked that each tracing be written before its fix. The tracings were committed first; eight fixes and a run of the whole suite followed 64 seconds after theirs, three more 77 seconds after theirs. The discussion window concluded from the seconds that the fixes had most likely been ready before, and told the user so. The work window's log, read one review later, shows that they were not: each tracing was written and committed, and the fix written in a later step; the window writes that fast. In that next review an uninvolved reader drew the same wrong conclusion from the times of the files.
- The user: the root-cause record must be written before the fix; the tree and the skeleton are written once, after a block is confirmed closed, and not during building ("中间写的那些都是错的，写了干嘛呢").
- How it stands: the standard says both at the steps concerned; the steps are out of the plan; what was already written into the two documents stays as it is until the close and is written anew then.

## Declined three times, and never traced (2026-12-31 to 2027-01-02, DigitalHome, Rust core pieces 8 and 9)

An outside reader found that an open question on the page ("go back to this backup?", "seal Amy?") keeps its old words while its thing changes elsewhere. It was declined in the comparison of piece 8's plans, in that of piece 9's, and in the review of piece 9 as built: each time with who would meet it, and with no root. Two others of that review went the same way. The user: "the point is not whether to fix them … from the problem itself, can one infer flaws of the structure?"

Laid beside the problems that had been fixed one by one, they met in five places where one fact had two holders. Two of the five were being changed already; the other three were tried: 81 lines fewer, and the rare symptoms gone without a line for any of them.

Looked up in the records of nine pieces: about 700 problems met while building have a number and a tracing. What was found in discussing, in comparing plans, by readers and by other AIs stands in the reviews, mostly without a number, and where it was declined mostly without a root. The fifth step, the skeleton, was answered "nothing" in about seven tracings of ten (428 of 619, counted by the first word of the answer).

What the standard said then: tracing comes "before anything is changed or proposed"; recording stood in the step of building only; its aim stood in the appendix; no step laid the problems side by side.

The new wording was tried on three of those findings, with agents that knew nothing of it, on the code as it was:
- The old chapter: the roots were found; "that structure is sound", since no harm follows. One of the three was to be changed.
- A first draft that only said "tracing and deciding are two things; rarity is no reason to stop": no better. "Skeleton: nothing missing", no change at all.
- A second draft, in which a tracing says nothing of rarity, harm or cost, and the fifth step has to describe the structure in which the problem could not arise: for all three that structure was written down; what to do stood apart, and was "left" for all three.
- The sweep, with that draft: one agent, 70 problems without causes, one question: the five places, and two more (the list of rules that is run only at the end; the bar above the page as a second place for one sentence).

