# conf

Subagents, skills and a CLAUDE.md section that give Claude Code a consistent workflow for every non-trivial task. You run each step yourself and each one suggests the next: agree on scope, write a spec, plan, build test-first, review, and verify before calling anything done.

## What's included

### Agents (`agents/`)

| Agent | Model | Effort | Tools | Use it for |
|---|---|---|---|---|
| `scout` | haiku | medium | read-only | Broad searches across many files, docs or web pages; "where/how is X" questions |
| `critic` | sonnet | medium | read-only | Reviewing a non-trivial change for bugs, security and design issues |
| `smith` | sonnet | low | edits code | Carrying out a plan or review findings test-first; preloads the `tdd` skill |

"Read-only" for agents with Bash is an instruction in the prompt, not enforced by permissions.

### Skills (`skills/`)

| Skill | What it does |
|---|---|
| `scope` | Settles the scope with you before any spec: a single-pass playback for a clear request, one question at a time for a vague one. Covers risks and feasibility, size and the smallest version worth shipping. Run it as `/scope`; it suggests `/spec` next |
| `spec` | Writes agreed scope or a behavior change up as a testable spec: numbered requirements (R) and non-functional requirements (NFR), data and interfaces, acceptance criteria that name the requirements they prove, and open questions. Run it as `/spec`; it asks where to save it and suggests `/blueprint` next |
| `blueprint` | Plans a change step by step, with architecture, interfaces and data models, a test strategy per criterion, rollout and rollback, acceptance criteria and phases, for `smith` to build. Run it as `/blueprint`; it asks where to save it and suggests asking `smith` next |
| `inspect` | Systematic debugging: reproduce, find the root cause with evidence, then fix with a failing test first |
| `report` | Explains what a change did and how it solves the feature or bug, or any task, feature or function and how it got there, from evidence: test runs, reports, git history. Runs only when you ask, as `/report` or in words; Claude suggests it after a change. Saves to `report.md` only when you ask |
| `tdd` | Test-driven development: red, green, refactor, one cycle per plan step, at the unit, integration or end-to-end level the plan's test strategy names |
| `land` | Commits, pushes, opens a PR or merges when you ask, up to the stage you name, following the branch, commit, PR and merge rules, which take precedence over Claude Code's defaults where they conflict |

### `CLAUDE.md`

A "Claude Code subagents" section that tells the main conversation when to use each agent and skill. Non-trivial work goes down a chain you drive: `/scope` → `/spec` → `/blueprint` → `smith` → `critic`. Claude runs only the step you ask for, then suggests the next. Scope, spec and plan are the `scope`, `spec` and `blueprint` skills, so they run in the main conversation, which skips a subagent's cold start and lets them ask you questions directly. Building is the `smith` subagent instead: its file reads, diffs and test output stay out of the main conversation, and it runs on its own model and effort, which Claude can raise for a risky change. Subagents load CLAUDE.md too (except the built-in `Explore` and `Plan`), so it also tells them to do their own task and report back instead of following the routing themselves. Because every session and subagent loads it, it stays short: the git rules live in the `land` skill, which loads only when you ask for git work.

## Workflow

```
small, obvious change      → do it directly
mechanical change          → do it directly, tests first (renames, config values, wording)
non-trivial change         → you run each step, and each suggests the next:
                                 /scope → /spec → /blueprint → smith (tdd) → critic
something broken           → inspect → fix test-first (tdd), or /blueprint for a big fix
after a change (optional)  → /report, only when you ask; also any time for a task, feature or function
before saying "done"       → run the tests or checks and read their output
git, only when you ask     → land: branch → commit → PR → merge (+ cleanup, issue to Done)
```

- `smith` and `inspect` write code test-first with `tdd`: a plan step's failing tests, run once, then the code that makes them pass. They run only the tests that cover the change, then lint and typecheck at the end, and never the full suite, which `land` runs only when you ask. Specs and plans don't ask for a full-suite run either, and each test command is kept under about 2.5 minutes, since a longer one is moved to the background and has to be waited for. Small, obvious changes skip it, along with the rest of the workflow.
- Mechanical changes skip the plan steps and `critic` however many files they touch: renames with every reference updated, config values, doc edits and rewording that keeps the meaning, as long as they don't touch logic, security, auth or data. Claude updates the tests that cover them first, if any, makes the change and runs the tests. A review costs a subagent re-reading the files from scratch, which is rarely worth it for a change with no logic in it.
- Claude runs no step you didn't ask for. After each one it suggests the next: `/scope` suggests `/spec`, `/spec` suggests `/blueprint`, and `/blueprint` suggests asking `smith` to build it, then `critic` to review. After `smith`, `critic` or `inspect` it also suggests `/report`.
- The `scope`, `spec` and `blueprint` skills run in the main conversation, so Claude asks you questions that would change the scope or plan as they come up.
- `spec` and `blueprint` ask each time whether to save their output to `docs/conf/tasks/<slug>/` (`spec.md`, `plan.md`), with a slug like `42-csv-export`, or keep it in the conversation. Saved files are kept out of git through `.git/info/exclude`, so no tracked file changes. A plan kept in the conversation goes to `smith` and `critic` as text in their prompt; in a later session it's gone, so run `/blueprint` again.
- After a `critic` `[plan]` finding or `smith`'s "The plan doesn't hold", run `/blueprint` again; other findings go back to `smith`.
- `smith` gets the plan as a path or as text, and the phase to build, so the plan is written for someone who hasn't seen the conversation. `smith` can't ask you anything: if it's blocked, it stops and reports what it needs, Claude asks you, then continues the same `smith` with your answer, or starts a new one with the plan, its report and your answer if it can't be continued. If the plan can't be followed without a design change, it reports "The plan doesn't hold" instead of redesigning.
- `critic` is a subagent too, so it reviews the change with fresh eyes. It takes the plan and spec as paths or as text, plus the phase, `smith`'s report (especially Deviations) and the changed files or commit range. It always runs the tests that cover the change plus lint and typecheck (never the full suite, but the app or end-to-end path where a criterion needs it), reports each requirement, NFR and acceptance criterion as met or not met, turns one it can't check into a Should-fix with a way to verify it, and marks a finding `[plan]` when fixing it needs a change to the plan. In a git repo it also checks `git status`, `git diff` and `git diff --staged` itself, and mentions any uncommitted work of yours that isn't part of the change without reviewing it.
- Claude commits, opens PRs and merges only when you ask, and stops at the stage you name, following the `land` skill. `land` runs the project's lint and type check before committing, and the full test suite only when you ask. It stays on the branch made for the task, or cuts one from the current branch (`123-short-name`, or `fix/short-name` without an issue), writes Conventional Commits that end in `(#123)` when there's an issue, and opens the PR against that parent branch with Summary, Changes and Testing sections. It merges once the branch is rebased onto its base and no review requests changes or has unresolved threads, without waiting for CI (it names any checks still pending or failed): a rebase merge for 1 commit, a squash merge for more. Then it deletes the remote and local branch, switches back to the parent and pulls. If there's an issue, it closes it or moves it to Done in whatever tracker it lives in (GitHub, Jira, Linear…), unless the merge already did, and comments with a link to the merged PR.

## Install

Needs bash, so macOS, Linux, or Git Bash/WSL on Windows. If you get "permission denied", run the script with `bash` in front, e.g. `bash install.sh`.

Get the package first. The commands below assume it's in `~/conf`:

```bash
git clone https://github.com/iamromandev/conf.git ~/conf
```

For all projects (`~/.claude`):

```bash
cd ~/conf
./install.sh --dry-run    # preview, including a diff of CLAUDE.md
./install.sh
```

For one project (its `.claude/` folder and CLAUDE.md), run it from the project's folder:

```bash
cd /path/to/your/project
~/conf/install.sh --project --dry-run
~/conf/install.sh --project
```

Start a new Claude Code session afterwards to load the changes.

To update later, pull the latest version and run the installer again the same way:

```bash
git -C ~/conf pull
```

The script:
- Copies the agents and skills, skipping any that are already identical.
- Replaces any installed agent or skill that differs from the package's, with no backup, so edits you made to one are lost. A skill folder is replaced whole, files you added to it included. Run with `--dry-run` first to see what would be replaced.
- Replaces the "Claude Code subagents" section of CLAUDE.md and leaves the rest alone, or adds the section at the end if it's missing. It prints a diff of the change and keeps no backup of the previous file.
  - The section runs from the `## Claude Code subagents` heading to the `<!-- conf: end of section -->` comment (Claude Code drops HTML comments, so it costs nothing). Everything in between is replaced, so keep your own rules and `@import`s outside it; lines before and after it are kept as they are. Code blocks aren't parsed, so a heading and end comment inside one count too.
  - A "Claude Code subagents" heading with no end comment after it, or with a `#` or `##` heading before its end comment, such as an older copy or an example of yours, is left alone. The section is added at the end, and the script warns about that line on every run until you delete or rename it.
  - If CLAUDE.md has more than one copy of the section, only the first is updated, and the script warns about the others so you can delete them.
  - Windows line endings and a byte order mark in your CLAUDE.md are kept.
  - If CLAUDE.md needs a change but it or its folder isn't writable, it stops before changing anything, agents and skills included.
  - With `--project`, it uses `./CLAUDE.md`, or `./.claude/CLAUDE.md` if that's where the project keeps it.
- Warns if another CLAUDE.md it can see (yours in `~/.claude`, or the current folder's) also has the section, or a heading of it without the end comment, since Claude Code loads all of them.
- Warns if the superpowers plugin is still enabled in your settings. Uninstall it with `/plugin` in Claude Code; its brainstorming and debugging skills overlap with `scope` and `inspect`.

Running it again is safe: unchanged files are reported as unchanged. The installer no longer removes skill folders from older versions of the package that aren't in `skills/` any more (for example an old `scout` skill, now an agent); delete them by hand.

**If your old section lives in a project's CLAUDE.md**, run the script with `--project` from that project too, or delete the section there. Otherwise that project keeps its old routing.

### OpenCode

To use the same agents, skills and rules in [OpenCode](https://opencode.ai), add `--target opencode` (the default is `--target claude`). It works with `--dry-run` and `--project` too:

```bash
~/conf/install.sh --target opencode --dry-run
~/conf/install.sh --target opencode
```

| Piece | Global | With `--project` |
|---|---|---|
| Agents | `~/.config/opencode/agents/` | `./.opencode/agents/` |
| Skills | `~/.config/opencode/skills/` | `./.opencode/skills/` |
| Rules section | `~/.config/opencode/AGENTS.md` | `./AGENTS.md` |

The rules section is replaced or appended in `AGENTS.md` the same way as in CLAUDE.md. OpenCode reads `CLAUDE.md` only when there's no `AGENTS.md` in the same scope (`~/.claude/CLAUDE.md` against `~/.config/opencode/AGENTS.md`, `./CLAUDE.md` against `./AGENTS.md`), so the section isn't loaded twice within a scope. If it's also in a `CLAUDE.md` whose scope has no `AGENTS.md` (for example `./CLAUDE.md` after a global install), the installer warns, because OpenCode would load both. Skills are copied as they are.

Agents are converted as they're copied, so `agents/` stays the only source:
- `mode: subagent` is added, `name`, `effort` and `skills` are dropped, and `color` becomes a hex value.
- `model` becomes an Anthropic ID: `anthropic/claude-haiku-5-5`, `anthropic/claude-sonnet-5-5` or `anthropic/claude-opus-5-5`. Set `CONF_MODEL_HAIKU`, `CONF_MODEL_SONNET` or `CONF_MODEL_OPUS` to use another provider or model.
- `tools` becomes `permissions` rules: `scout` and `critic` deny `write` and `edit`, and `smith` allows them.
- `smith` has no `skills:` field in OpenCode, so its body gets a last line telling it to load the `tdd` skill.
- An agent with a frontmatter key the converter doesn't know stops the install before anything is written.

Checked with OpenCode v2.2.6 through `opencode debug agents`: the converted agents load with the right models, colors and deny rules. Not checked: a live run (it needs a provider login), whether `edit` as well as `write` is enforced, the `effort` setting (OpenCode has no matching field here, so it's dropped), and invoking a skill from OpenCode.

To undo an OpenCode install, delete the installed agents and skills and the section in `AGENTS.md` (it ends at the same end-of-section comment).

### Editing the files

If you change an agent's or skill's `description`, keep it plain, unquoted text that starts with a letter. Avoid ` #`: YAML reads it as the start of a comment, so the rest of the description is silently dropped. Avoid a colon followed by a space (e.g. "step by step: write…") or at the end, too, which isn't valid YAML. If you need either, wrap the description in single quotes and double any apostrophe inside (`it''s`). Don't wrap it in double quotes (the OpenCode install refuses that, and `>`, `|`, `[` and `{` forms, with "unsupported description form"): `scout`'s description contains double quotes, so the frontmatter would stop parsing. Claude Code then skips the agent, or loads the skill without a description.

`CLAUDE.md` must start with the `## Claude Code subagents` heading, end with the end-of-section comment, and have no other headings or end-of-section comments; the installer stops if it doesn't. Reword, add or remove lines freely: installs get the new wording on their next run, since the whole section is replaced. Leave the heading and the end-of-section comment as they are (`HEADING` and `END_MARK` in `install.sh`): the installer finds installed sections by them.

### Manual install

Copy `agents/*.md` to `~/.claude/agents/`, each folder in `skills/` to `~/.claude/skills/`, and paste `CLAUDE.md`, including its last line (the end-of-section comment), into your own CLAUDE.md in place of any existing "Claude Code subagents" section.

## Undo

Delete the "Claude Code subagents" section from `CLAUDE.md` (it ends at the `<!-- conf: end of section -->` comment), and the installed agents and skills you no longer want. The installer keeps no backups of what it replaced. Saved specs, plans and reports live in each project's `docs/conf/tasks/`; delete them, and the `**/docs/conf/tasks/` line in that repo's `.git/info/exclude`, if you no longer want them.

## Tests

`tests/regress.sh` runs `install.sh` through about 150 checks, including the OpenCode target (paths, the agent conversion, `--project`, `--dry-run` and an unconvertible agent): fresh installs and re-runs, `--dry-run`, `--project`, replacing an installed section with your own lines around and inside it and after a line is reworded, and CLAUDE.md edge cases such as code blocks, headings without an end comment, duplicate copies, Windows line endings and byte order marks. It compares the resulting files byte for byte, and checks the agents' models, the routing in CLAUDE.md and the README against each other, that the installer leaves old skill folders alone, that `scope`, `spec` and `blueprint` are model-invocable, inline and name their next step, that CLAUDE.md routes non-trivial work down that chain, and that `report` has valid frontmatter, user-only wording and its sections.

```bash
bash tests/regress.sh
```

Every run works in a new temp folder with its own `HOME`, so your `~/.claude` is never touched. The folder is deleted when all checks pass and kept when one fails (or always, with `KEEP=1`). It needs bash and the usual Unix tools; with Ruby installed it also checks that every agent's and skill's frontmatter parses. To test another copy of the package, pass its folder: `bash tests/regress.sh path/to/conf`.

## Naming

The names avoid clashes with Claude Code's built-ins:
- `scout`, not `Explore`, because a built-in agent uses that name. A clearly different name also makes the two easier to tell apart.
- `critic`, not `review`, because `/review` is a built-in alias of `/code-review`.
- `smith` has no built-in to avoid; it's a one-word role like `critic` and `scout`.
- `blueprint`, not `plan`, because Claude Code has a `/plan` command.
- `inspect`, not `debug`, because `/debug` is built-in.

Because `scout` doesn't replace the built-in `Explore`, Claude can still use `Explore` on its own, which may run on a different model and returns its own report format. That's an accepted trade-off; naming the agent `Explore` instead would make your version replace the built-in everywhere.
