# Testing Requirements

## Where tests go

Put tests where a wrong result would go unnoticed and cost something: code that computes values
people act on, code that changes or stores data (saving, loading, converting old formats, import and
export), and code that decides what is allowed. Code whose failure anyone would spot at a glance,
such as layout or wording, needs few tests or none.

Coverage figures are not a target. A line that ran is not a line that was checked. Use a coverage
report only to find code in the places above that no test reaches.

## Kinds of test

Every project's suite covers all three kinds. Each change uses the kind that would catch its failure:

- **Unit** — one function on its own. Catches wrong calculations and edge cases.
- **Integration** — several parts together. Catches parts that work alone but disagree.
- **End-to-end** — the whole app, driven as its user drives it. Catches an app that does not start,
  a control wired to nothing, a main flow that no longer completes.

## Test-Driven Development

MANDATORY workflow:
1. Write test first (RED)
2. Run test - it should FAIL
3. Write minimal implementation (GREEN)
4. Run test - it should PASS
5. Refactor (IMPROVE)

## Troubleshooting Test Failures

1. Use the `tdd` skill (test-first workflow)
2. Check test isolation
3. Verify mocks are correct
4. Decide whether the code or the test is wrong by "When an existing test fails" below

## Skill Support

- **`tdd` skill** - Use PROACTIVELY for new features; enforces write-tests-first

## What a test costs to run

A test needing a browser, database, container, or server starts that resource **once per run**, not
once per test. Each test gets an isolated slice of the running resource — a fresh browser context, a
rolled-back transaction, a schema per worker. Reuse the process; never reuse the state.

Spawning per test is the obvious way to write a harness and is fine at ten tests. At two hundred the
startup dwarfs the assertions and the suite takes minutes. If a suite is already slow, use the
`speed-up-tests` skill, which measures before changing anything.

A test that needs the whole machine — a real browser session, or any timing measurement — runs alone,
never beside other tests. Parallel load slows it unpredictably and it reports as flaky. Prefer counting
work (calls, reads, allocations) over measuring time; a count gives the same figure on any machine.
Never fix a flaky timing test by moving its threshold.

## A test must be able to fail

A green test proves something only if it could have gone red. These are the ways it can't:

- **Break the code once and watch it fail.** Before trusting a guard, introduce the defect it exists
  to catch and confirm it goes red. A guard that passes on its first run is suspect until then.
- **Assert what the code did, not a flag it set.** `feasible: true` holds for a plan that placed
  nothing. Assert a count, or compare against a figure worked out separately.
- **Don't trust a hand-kept list.** When every member of a set must be handled — every entry in a
  registry, every kind of mark drawn — take the set from what the code produces when it runs. A list
  typed into the test cannot see the member that was forgotten.
- **Read the result through a path the change did not touch.** Reading an answer back through the
  component under test agrees with itself, right or wrong.
- **Check the test data reaches the code.** Before reading "no effect" as a result, confirm the data
  actually executes the path in question. A test that never reaches a branch says nothing about it.
- **Check that a loop's assertions run.** An assertion inside a loop over results proves nothing if
  the fixture produces one result. Assert the count first.
- **Put a threshold between two measured figures.** Where a limit separates good code from bad,
  measure both and check the limit falls between them, not just clear of the good one.
- **Draw it if it only exists when drawn.** Layout, colour, focus and interaction need a test that
  renders or drives the real thing. Asserting the helper underneath cannot see them.
- **A claim in a document is not a check.** A design note, comment or tooltip saying what the code
  does is evidence of nothing. Test the behaviour it describes, not its words. Where the property is
  computable, the suite computes it.
- **Find every reader before changing what a value means.** When a change splits one meaning into
  two, list everything that reads the value and decide each one. Expect more readers than writes.

When a change alters how something is deferred, bounded or triggered, re-prove the guards that depend
on it. A new limit can shrink a fixture until its guard no longer fires.

## A test checks behaviour, not wording or layout

A test should fail when the behaviour breaks, and only then. A test that fails when someone rewords a
sentence, renames a function or moves code has cost something and caught nothing.

- **Check the fact, not the sentence.** For "3 steps could not be placed", check the 3 and which
  steps, or that a message is shown at all. Never the exact wording.
- **Pin exact text only where the text is what must hold:** a file format, an export, a prompt that
  must match its source file, escaping. Say so in the test name.
- **Don't scan source code as text.** A test that reads a `.js` or `.html` file and pattern-matches
  how it is written breaks on every refactor. Test the behaviour instead. Scan only for what no
  running test can see, such as a forbidden API or a security header, and say why in the test.
- **Don't restate the code.** `assert.equal(PAGES.length, 5)` breaks on every intended change and
  catches no bug. Assert what the constant makes the app do.

## When an existing test fails

Name the behaviour the test protects: something a person, another program or a saved file depends
on. Then decide which case it is:

1. **That behaviour broke.** Fix the code, not the test.
2. **That behaviour changed on purpose.** Update the test to the new behaviour.
3. **That behaviour did not change.** The test was checking wording or code layout. Rewrite it to
   check the behaviour. If no behaviour can be named, delete it.

Report every case-3 rewrite and deletion, naming the behaviour or saying none could be named. Never
edit a test to match the new code without first deciding which case it is.

## Test Structure (AAA Pattern)

Prefer Arrange-Act-Assert structure for tests:

```typescript
test('calculates similarity correctly', () => {
  // Arrange
  const vector1 = [1, 0, 0]
  const vector2 = [0, 1, 0]

  // Act
  const similarity = calculateCosineSimilarity(vector1, vector2)

  // Assert
  expect(similarity).toBe(0)
})
```

### Test Naming

Use descriptive names that explain the behavior under test:

```typescript
test('returns empty array when no markets match query', () => {})
test('throws error when API key is missing', () => {})
test('falls back to substring search when Redis is unavailable', () => {})
```

## Related rules

- [code-review.md](code-review.md) — the review checklist's test items.
- [development-workflow.md](development-workflow.md) — where the TDD step sits in the pipeline.
