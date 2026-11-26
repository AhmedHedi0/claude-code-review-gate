# claude-code-review-gate

Two rule files, a design-review sub-agent and a writing skill for Claude Code.
Together they make Claude Code check its own changes against rules I wrote
from AI-generated code I had to rewrite, before a human reviews them. I call that check
the gate. It is a set of instructions the agent follows; no hook blocks a
change that skips it. This is my personal workflow. I have no measurements
of its effect; this README describes what it checks and how I run it.

## The problem: correct code that still needed rewriting

Coding agents wrote code for me that was not technically wrong, but was overly
verbose and made unnecessary assumptions. The agent added unrequested retries, guards against inputs
nothing produces, `except Exception` blocks that hid failures, a second code
path beside an existing one, and tests that could not fail.

## The method: rewrites become rules, and the rules become a gate

1. **Collect the rewrites.** When I rewrote code an agent wrote for me, I
   recorded the change and the question that prompted it.
2. **Turn recurring lessons into rules.** [`rules/simplicity.md`](rules/simplicity.md)
   holds them as short, concrete bullets: scope, placement, structure, APIs,
   failure handling, tests, comments and commit messages. The file teaches one
   habit above all: ask questions rather than give orders ("why make this
   configurable?", "what is this protecting against?"). A question the author
   cannot answer in one sentence is the finding.
3. **Gate every change.** Claude Code loads the rules into every session, so
   the agent writes against them from the start. Before I ask a human for
   review, Claude re-reads the full diff against the rules and simplifies it.
   Then a sub-agent that has not seen the conversation reads the diff and
   lists what each new file or function is missing that similar existing
   ones have. For a
   design document, the [`simplicity-reviewer`](agents/simplicity-reviewer.md) agent
   audits the design before any code exists.
4. **Grow the rules.** When a change still needs fixing after the gate, the lesson
   goes into the rule it sharpens. The file is capped at 1600 words, so a new
   lesson replaces a weaker one instead of piling up.

[`skills/clarity`](skills/clarity/SKILL.md) applies the same idea to prose:
design documents, reports and READMEs.

## What the repository contains

| File | What it does |
| --- | --- |
| `rules/simplicity.md` | The core rules, loaded into every session. |
| `rules/security.md` | Secret-handling rules. |
| `agents/simplicity-reviewer.md` | A read-only sub-agent that audits a design document against the simplicity rules. Every finding names something to delete, move or inline. |
| `skills/clarity/SKILL.md` | A writing skill based on Joseph Williams' *Style: Lessons in Clarity and Grace* and Huckin & Olsen's *Technical Writing and Professional Communication*. |

The agent is a "Goldfish" reviewer in the
[Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model):
it sees the document and its sources, not the conversation, so it cannot
share the author's assumptions. Its layout (read-only mandates, role, audit
vectors, severity output) is adapted from EGM's `agents/zoom_out.md`, licensed
under [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0). The standard
it applies and its rule that every finding deletes, moves or inlines are mine.
It runs without EGM installed.

## Install

```sh
mkdir -p ~/.claude/rules ~/.claude/agents ~/.claude/skills
cp rules/*.md ~/.claude/rules/
cp agents/simplicity-reviewer.md ~/.claude/agents/
cp -r skills/clarity ~/.claude/skills/
```

Claude Code reads `~/.claude/rules/` in every session. Ask for the agent by
name ("review design.md with the simplicity-reviewer agent"); the skill loads when
you draft or revise a document, or when you type `/clarity`. The agent's
`omitClaudeMd` setting needs Claude Code 2.1.271 or later.

## Example: one function before and after the gate

I wrote this example for the README; it does not come from any codebase. A
coding agent produced the first version of a function that reads a port from
a JSON config file:

```python
import json


def load_port(path: str, default: int = 8080, retries: int = 3) -> int:
    for attempt in range(retries):
        try:
            with open(path) as f:
                config = json.load(f)
            port = config.get("port", default)
            if not isinstance(port, int):
                port = int(str(port))
            return port
        except Exception:
            if attempt == retries - 1:
                return default
    return default
```

The rules make the agent ask three questions about this function:

- *Why retry reading a local file?* Nothing in the task asks for it
  ("Invent no requirements").
- *Who wants port 8080 when the file is missing or the key is misspelled?*
  Nobody: the error disappears and the service listens on a port no one
  configured ("Propagate by default").
- *What stops `{"port": 0}` or `{"port": "eighty"}`?* Nothing: `0` comes back
  as the port, and `"eighty"` falls into the catch-all and becomes 8080
  ("validate at the boundary").

The version that passes the gate:

```python
import json
from pathlib import Path


def load_port(path: Path) -> int:
    port = json.loads(path.read_text())["port"]
    if type(port) is not int or not 1 <= port <= 65535:
        raise ValueError(f"{path}: port must be an integer in 1-65535, got {port!r}")
    return port
```

A missing file now raises `FileNotFoundError`, a misspelled key raises
`KeyError`, and a bad port raises `ValueError` naming the file and the value.

## License

[MIT](LICENSE), except the parts of `agents/simplicity-reviewer.md` adapted from
the Elephant-Goldfish Model, which remain under Apache-2.0; the file's header
says what changed.
