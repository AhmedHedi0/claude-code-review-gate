# Simplicity & Reviewer-Grade Judgement

Derived from rewriting AI-generated code that was not technically wrong, but
overly verbose and made unnecessary assumptions. Correct code that is verbose
or speculative is still a defect.

**The habit to copy:** ask questions rather than issue directives — "does this
belong in this layer?", "why make this configurable?", "what is this protecting
against?", "what is this test testing?". **A question you cannot answer in one
sentence is the finding**, and the exit condition is changing the code, not
winning the reply.

## Scope: build only what was asked

- **Invent no requirements.** No ordering, priorities, retries, fallbacks or
  knobs "in case"; no code without a caller. But a constant that is really
  deployment policy belongs in config. When several producers feed one
  consumer, make them follow the convention; parse only the fields you need.
- **Name a threat that can still occur for every guard.** If you cannot, delete
  the check, lock, `try/except` or defensive `str(x)`. Verify the trigger
  still exists upstream before mitigating it.

## Placement: does this belong here at all?

- **Ask the component question before the design question.** A module in the
  wrong component is wrong however clean, and only the tree it sits in shows
  it. When offering or choosing placement options, include "a module of its
  own"; never import from a sibling module to avoid creating one.
- **Grant the narrowest dependency.** An allow-list, build-file `deps` or
  visibility entry names exactly what is imported (`app.core.paths`, not
  all of `app.core`). Never grow a list the codebase marks discouraged; ask
  its code owners.
- **Match siblings on convention, never on dependency grants.** Copy naming,
  flags, log format and layout. A new artefact of an existing kind gets
  everything its siblings have (the `py.typed` marker), or a written reason why
  not, decided at plan time.
- **Before copying from a sibling, learn what it is for.** Find an artefact's
  purpose (`git log -S`) before dropping it; grep everything that reads a
  process-wide switch before copying it; name what a sibling test pins, and
  drive any producer it never runs.
- **Keep a package `__init__.py` free of behaviour.**

## Structure: one path, right altitude

- **Reuse the existing path; never write a parallel one.** Feed the existing
  builder or store through a small adapter. Check vendored dependencies before
  hand-rolling.
- **Keep one source of truth.** Drop a parameter or payload field that can be
  derived from the others. Two sides that must agree on a value take it from
  one place.
- **Keep policy at the layer that owns it.** Low-level modules give mechanism;
  the caller owning the workflow applies policy.
- **Dispatch explicitly (`match`)**; never fall out of a branch into shared
  code.
- **Never share a mutable object as a module constant or default argument.**
  Use a factory.
- **Put process-wide switches under `if __name__ == "__main__":`**, not in
  `main()`, which tests call. To keep log records off stderr, use a root
  `NullHandler`, not `logging.disable`.
- **Inline single-use helpers.** Extract on a second caller, or to name an
  invariant (`_assert_<invariant>`, a keyword-only test builder). No section
  banner comments.
- **Prefer the plain form.** One `defaultdict(int)`, not parallel counters;
  lazy generators, not materialize-and-sort; the stdlib one-liner, not a
  framework object.

## APIs: make misuse impossible, validate at the boundary

- **Make the invariant hold at the definition site**, not at every call site:
  constrain inputs in the schema (a loud 422, never a silent drop), and bound
  external values before persisting them.
- **Validate the value of persisted state, not only its format**, and self-heal
  on a bad value: the one fallback this file asks for.
- **State user-facing behaviour on the surface the user meets:** `--help`, the
  error message, the exit code.
- **Use domain types for values with identity**, and keyword-only arguments
  where positional swaps are plausible.
- **Validate before you touch the filesystem.**

## Failures: handle each once, where the caller can act

- **Propagate by default.** Raise only when a layer above has a policy for it.
  When the immediate caller must branch, return a closed union of frozen
  dataclasses and end the `match` with `assert_never`.
- **Write one `try/except` per distinct failure mode**, where the response is
  decided; after fixing one escape path, re-scan the function for the others.
  Never `except Exception: pass`. The outermost frame (daemon loop, CLI top
  level) may catch broadly, with `logger.exception`, a non-zero exit or
  `continue`, and a check that it never fired: the harness for a daemon, one
  test per failure mode for a CLI.
- **Know which exceptions your handler catches.** Check the hierarchy
  (`ReadTimeout` is not a `ConnectionError`). Widening changes policy for every
  sibling newly matched: `except OSError` also catches a full disk.
- **Make a guard implement the policy its comment states**, not a proxy for it
  (`if e.errno != errno.ENOTEMPTY: raise`, not `if not target.exists(): raise`).
- **Don't pre-check what the real operation will report**, unless the
  operation is expensive or irreversible.
- **Give a failure its diagnostics and the recovery step.** Full output,
  `e.add_note(...)`, one message per cause; no retry hiding it.
- **Wait for the end state, not for the command that requests it.**

## Tests: real boundaries, small numbers

TESTING.md, where the repo has one, wins on test levels, injection and
naming; these rules apply where it is silent.

- **Watch a test go red by assertion before trusting it.** Mutate each clause
  of its name, not only the whole fix. Under root, `chmod(0o000)` never
  raises: monkeypatch the raising call.
- **Mutate the producer, not only your own code.** A contract test that writes
  `"version": 2` itself stays green when `SCHEMA_VERSION` changes.
- **Use only inputs production can produce**, strong enough to reach the
  check. A case pinning input no producer creates is a guess: delete it.
- **Make a false pass impossible.** Build the setup so the result can only come
  from the code under test, and derive expected values from it. Prove a
  negative inside the fake: `pytest.fail()` on the forbidden call, a counter
  for the paired positive.
- **Assert the structure, not a cosmetic string**, and the half of the output
  only the fixed behaviour produces.
- **Test one behaviour per test, named `test_<condition>_<expected>`.** Close a
  false-pass risk with a precondition assert (`assert x is not None`), never by
  merging tests. Merge only two assertions on one request about one outcome
  (response and log).
- **Keep no duplicate tests.** Re-check the whole file after every addition.
  Audit by branch to find gaps; add a test only for an outcome no other test
  protects.
- **Find the seam before reaching for `patch`**, and intercept at the real
  boundary (`responses`, `httpx.MockTransport`). A test-only parameter needs a
  working default and its reason on the line.
- **Poll a condition, never `sleep()`**, and name the timeout after the
  condition. Use small numbers and injected clocks, not production constants
  or tolerances.
- **Never test the mock.** Strip fixtures the assertions don't use; a test that
  wraps its body in `try/except: pytest.fail` or ends `assert True` is not a
  test. Test files follow the behaviour, not the module.

## Comments, docs and commit messages

- **State in a comment only what the code cannot show:** a contract, an
  invariant, a trap, a normative source, the reason for a non-obvious choice at
  a security boundary. Never narrate the next line or justify the change.
  Re-derive a comment when the code changes. Docstrings meet the same bar.
- **Give prose added to a document a place in its structure:** a heading at
  its neighbours' level, or the section that owns the topic.
- **Commit subject: `component: lowercase imperative naming the behaviour
  outcome`**, tests included. Body: the defect as consequence, then what
  happens now; none if the subject says it all, never a restatement of the
  diff. Length is earned only by a refuted hypothesis and a verification run.

## Before requesting review

- **Re-read the full diff yourself and simplify first.** For each element:
  which requirement demands it, and what breaks if it goes? If nothing, delete
  it. An incidental edit is a self-review failure.
- **Have a sub-agent read the diff cold, without the plan**, and list what each
  new artefact lacks against its nearest sibling.
- **Treat a plan decision, a reviewer's proposal and a reviewer's figures as
  hypotheses.** Test them, and surface a collision instead of silently
  substituting. "The plan decided it" never answers a finding.
- **Probe runtime behaviour; never reason about it.** Run a throwaway script or
  simulation; a comment defending a margin is not evidence.
- **Delete dead code wholesale** (flag, writer, dependency and tests) and say
  how deadness was verified.
- **Own the consequences your change creates**, even when the fix lands
  elsewhere, and put each change in the commit whose feature it serves.

## Keeping this file small

At most 1600 words (`wc -w`). Fold a new lesson into the bullet it sharpens, or
replace the least-applied bullet.
