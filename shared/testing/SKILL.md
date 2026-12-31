---
name: testing
description: "Regression-test policy and isolated test runs. Use when adding or changing tests, or running a program under test."
---

# Testing

## Regression tests

Add or change a regression test when its evidence justifies its maintenance
cost. The critical cases are security, authentication, data loss or
corruption, parsing of untrusted input, and public contracts. Other code gets
no new test by default; trivial edits need no new test. Keep the repository's
existing test framework and conventions, and avoid tests that only match
implementation details, wiring, echoes, exact prose, or defaults. A test that
cannot exercise the changed behavior is not evidence; report what remains
unverified.

When a bug calls for a regression test, a correct seam is the condition from
`diagnosing-bugs`: test at the seam that exercises the real failure path,
not a shallow substitute. Use the smallest useful test that goes red before
the fix and green after it.

## Running a program under test

Give a program under test its own surroundings: home directory, preferences,
server or socket, and account. Before the first run, name what it writes
outside the repository and point each at a scratch place. What cannot be
redirected, such as macOS's audio daemon, needs the user's word first. Stop
what you started.
