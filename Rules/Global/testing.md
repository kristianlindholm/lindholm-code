# Testing Requirements

## Where tests go

Put tests where a wrong result would go unnoticed and cost something: code that computes values
people act on, code that changes or stores data (saving, loading, converting old formats, import and
export), and code that decides what is allowed. Code whose failure anyone would spot at a glance,
such as layout or wording, needs few tests or none.

A confirmed bug always gets a failing test first, wherever it is: it already went unnoticed once.

Coverage figures are not a target. A line that ran is not a line that was checked. Use a coverage
report only to find code in the places above that no test reaches.

## Kinds of test

Every project's suite covers all three kinds. Each change uses the kind that would catch its failure:

- **Unit**: one function on its own. Catches wrong calculations and edge cases.
- **Integration**: several parts together. Catches parts that work alone but disagree.
- **End-to-end**: the whole app, driven as its user drives it. Catches an app that does not start,
  a control wired to nothing, a main flow that no longer completes.

## Test-Driven Development

Use the `tdd` skill: write the test, watch it fail, write the least code that passes, then refactor.
Structure tests as Arrange-Act-Assert, and name each test for the behaviour it checks.

## What a test costs to run

A test needing a browser, database, container, or server starts that resource **once per run**, not
once per test. Each test gets an isolated slice of it: a fresh browser context, a rolled-back
transaction, a schema per worker. Reuse the process; never reuse the state. If a suite is already
slow, use the `speed-up-tests` skill.

A test that needs the whole machine (a real browser session, or any timing measurement) runs alone.
Prefer counting work (calls, reads, allocations) over measuring time. Never fix a flaky timing test by
moving its threshold.

## A test must be able to fail

A green test proves something only if it could have gone red.

- **Break the code once and watch it fail.** A guard that passes on its first run is suspect until then.
- **Assert what the code did, not a flag it set.** `feasible: true` holds for a plan that placed
  nothing. Assert a count, or compare against a figure worked out separately.
- **Take the set from the running code, not a hand-kept list**, when every member must be handled.
- **Read the result through a path the change did not touch.**
- **Check the test data reaches the code** before reading "no effect" as a result.
- **Check that a loop's assertions run.** Assert the count first.
- **Put a threshold between two measured figures**: the good and the bad, not just clear of the good.
- **Draw it if it only exists when drawn.** Layout, colour, focus and interaction need a test that
  renders or drives the real thing.
- **A claim in a document is not a check.** Test the behaviour it describes, not its words.
- **Find every reader before changing what a value means**, and decide each one.

When a change alters how something is deferred, bounded or triggered, re-prove the guards that depend
on it.

## A test checks behaviour, not wording or layout

A test should fail when the behaviour breaks, and only then.

- **Check the fact, not the sentence.** For "3 steps could not be placed", check the 3 and which
  steps, or that a message is shown at all. Never the exact wording.
- **Pin exact text only where the text is what must hold:** a file format, an export, a prompt that
  must match its source file, escaping. Say so in the test name.
- **Don't scan source code as text.** Test the behaviour instead. Scan only for what no running test
  can see, such as a forbidden API or a security header, and say why in the test.
- **Don't restate the code.** `assert.equal(PAGES.length, 5)` catches no bug. Assert what the
  constant makes the app do.

## When an existing test fails

Name the behaviour the test protects: something a person, another program or a saved file depends
on. Then decide which case it is:

1. **That behaviour broke.** Fix the code, not the test.
2. **That behaviour changed on purpose.** Update the test to the new behaviour.
3. **That behaviour did not change.** The test was checking wording or code layout. Rewrite it to
   check the behaviour. If no behaviour can be named, delete it.

Report every case-3 rewrite and deletion. Never edit a test to match the new code without first
deciding which case it is.
