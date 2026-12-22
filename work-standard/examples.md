# Examples

Real cases, each under the rule it illustrates. They are not rules themselves: read them to see what a rule looks like in practice, and judge new situations for yourself. All come from Linlin's DigitalHome project (the old Mate, rewritten as Linked).

## The endless lock

*The core mistake (`SKILL.md`)*

A conversation lock could be set to last until the AI itself unlocked it, with no end time. To keep such a lock from holding forever, Claude added an emergency button and, as Linlin recalls, ideas like having the app wake the AI after a long lock. Linlin asked: who needs a lock that never opens? Every lock now has an end time (at most seven days), and the button went with the hole.

## Filter at export

*Read the original words and purpose (`SKILL.md`)*

Twice Linlin made the same point. In the first review, the old log had special rules for which errors were not recorded; her idea was to record every error with a tag and choose at export. Later, a set of rules for keeping message text out of the log turned out to have three ways around it; her words: "日志该怎么记就怎么记，不想要的东西导出时筛…导出的是别人的，那才要筛." Her purpose both times: no filtering rules when writing; filtering at export is simpler. Meanwhile the design had sent every error through one function so that an error-log feature could hook onto it; the skill then turned that into a coding rule for all projects, "errors leave through one exit", and a later summary told it back as "the log must take everything", as if that were her aim.

## Four additions to a one-line design

*Thinking it through, question 3 (`discussing.md`)*

Live updates for the page began as one sentence: whoever's data changes says so. Claude then added four things (a narrowed re-check scheme, version markers, a "recently changed" list, data split into two kinds), and Linlin kept finding it odd. Asked one by one, each guarded against something that did not exist:

- "too heavy" had never been worked out, and cost nothing;
- "left hanging when someone forgets to delete it" was a fault of the old approach, which the new cards no longer had;
- "don't resend on reconnect" had already been judged no problem, and refetching on reconnect is what the industry does.

All four went; the one sentence stayed. When Linlin finds something odd, count what was added on top of the first version.

## Thousands of messages

*Look sideways (`root-cause.md`)*

As Linlin recalls it: a chat with thousands of messages was slow. The first fix drew only the messages on screen, but loading still took everything at once, and the list of past chats was drawn whole too. All of these work by one principle and should have been looked at together.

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

## Tests that pass on an empty shell

*Tests (`building.md`)*

Ten tests were written first for a small unit and run against an empty shell. Seven failed as they should. Three passed anyway: they check that nothing happens, and an empty shell does nothing. Only switching off each rule in the finished code showed that those three guard anything. The same switching-off first missed six rules; five of them were one decision checked in two or three places, and the fix was to remove the repeats.
