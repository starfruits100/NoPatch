# Building and checking

## Build the plan

- Build exactly what the plan says. When you think "this might come in handy": note it, report it, take it back to discussion, and add it only once it is decided.
- Find the cleanest way to write it, even when it isn't the fastest to write.
- Outside the part you are changing, touch nothing; report what you saw elsewhere.
- Removing a feature: remove all of it, leaving nothing behind.

## Tests

- Write the test first and see it fail, wherever you can. Where you can't (you must first find out how a tool behaves, say), work another way, and record in the review what you did instead and why.
- Once the code is written, switch off each rule in turn and see its test fail. This also catches the tests that "seeing it fail first" could not.
  *Example.* Ten tests were written first and run against an empty shell. Seven failed as they should; three passed anyway, because they check that nothing happens and an empty shell does nothing. Only switching off each rule in the finished code showed that those three guard anything.

## Before saying it is done

Run it in this session and read the result yourself.

## After building

1. An uninvolved subagent compares the code with the plan and finds three kinds of problem: missing or half done, done but not asked for, done wrong, each quoting the line of the plan it concerns. Tell it what to look at hardest; give it the list of what is known and deliberate, and ask where the reasoning behind any of it is wrong.
2. Each of its findings: the reasoning (`root-cause.md`), then wait for review before fixing.
3. Update the requirement tree, the skeleton and the debt register.
4. Report as `reporting.md` says under "After building".
