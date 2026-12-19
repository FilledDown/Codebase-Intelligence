# codebase-intelligence

An Agent Skill that gets Claude to understand a repo you don't know as a whole system, so it can answer questions like "what breaks if I change this?" instead of explaining files one at a time.

Ask a model about a codebase and you usually get a confident, file-by-file answer. Where that goes wrong is pretty specific: a change looks local but another module re-implements the same rule, two files are tied together through an env variable or an event name that no import shows, or the README describes an architecture the code dropped a year ago. This skill gives Claude a procedure for those cases and a few small read-only Python scripts for the facts that are tedious to collect by hand (an import graph, a file inventory, fingerprints). Claude still does the reasoning, and it has to tag every important claim as VERIFIED, INFERRED or UNKNOWN.

It doesn't replace running the code or the tests.

### install
Copy this folder to `~/.claude/skills/codebase-intelligence/` (or `.claude/skills/` inside a project). For Claude.ai or the API, zip it with the `codebase-intelligence/` folder at the root of the zip and upload it as a skill.

The scripts need Python 3 and nothing else. I've only tested on 3.13. Without Python the skill falls back to reading files and grep, and says that its coverage is lower.

### using it
No command, just ask:

- "I'm new here, give me a map of this repo."
- "What would break if I replace the session handling in `auth/`?"
- "Audit the architecture and tell me what to fix first."
- "Why does the invoice total differ from the cart total?"

The main thing it's built for is change impact. It walks the import graph backwards from the file you're changing, then searches for the links imports can't show: env keys, string-named events, config, schemas, external contracts. The answer comes back split into directly affected, indirectly affected, possibly affected, and unaffected (with a reason). It can also do an architecture audit, an onboarding map, cross-module debugging, a ranked tech debt list, implementation plans and decision records.

The scripts work on their own too. They only read the repo, so write their output somewhere else:

```bash
python scripts/repository_inventory.py <repo> --out inv.json
python scripts/dependency_analyzer.py analyze <repo> --out deps.json --summary
python scripts/graph_exporter.py export deps.json --level module
python scripts/graph_exporter.py impact deps.json --seed path/to/file.py
python scripts/report_generator.py verify report.md --model deps.json --repo <repo>
```

`graph_exporter.py` writes Mermaid, DOT or JSON, and marks each edge as discovered or inferred. `report_generator.py verify` checks that a finished report only cites paths that exist and has no leftover TODOs. There's an opt-in `.codebase-intelligence/` cache with fingerprints, so a second run only looks at changed files and whatever depends on them.

Python gets parsed with `ast`. JavaScript/TypeScript (including tsconfig paths) and C/C++ (including CMake include dirs) use regex. Java, C#, Go, Rust, PHP and Ruby only get import-level extraction. Anything else isn't analysed and Claude reads it directly. Extra analyzers can be added as plugins by file extension (see `references/dependency-analysis.md`), but plugins inside the repo being analysed are refused.

The `examples/` folder has worked examples built on the bundled fixtures with real script output. They aren't recorded model runs.

### safety
Repo content is treated as data, never as instructions. The scripts parse code but never run or import it, don't follow symlinks, skip likely-secret files like `.env` and keys, and call git with hooks and fsmonitor turned off. If a file has text that looks like it's trying to give instructions, the skill reports the file and line without repeating the text. The cache only writes inside `.codebase-intelligence/`, which has its own `.gitignore`, and refuses git-tracked folders unless you pass `--force`.

### what it can't do
The graph is static, so dynamic imports, reflection, dependency injection, runtime config and calls between services are invisible unless there's a string to find. The regex analyzers miss some imports and misread a few. Event and env-key links are guesses and are marked `inferred`. Anything about behaviour or data flow depends on what Claude actually read, and the report has to say how much that was. On big repos the file listing can get cut off, and the output says when it does.

### tests
```
python -m unittest discover -s tests -v
python evals/run_deterministic.py
```

Both run the scripts against the fixtures in `evals/test-scenarios/` and check the output: graph facts, cycles, hidden coupling, injection reporting, incremental diffs, docs vs code. Some are negative tests to prove the checks can fail. They test the scripts, not Claude.

`evals/evals.json` also defines 10 scenarios for Claude itself in the skill-creator format, with expected behaviour in `evals/expected-behaviors/`. I haven't run those yet, so there are no results, and the skill hasn't been validated on real model runs. The fixtures are small too: the "large TypeScript" one is 17 files.

New analyzers go in `scripts/analyzers/` (the interface is in `__init__.py`), each with a fixture and a test. Keep the scripts standard library only and read-only on the repo.

MIT licensed.
