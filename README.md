# delab skills

Shared coding practices for the Erlich lab (delab), packaged as a **Claude Code
plugin** (three skills plus a couple of slash commands) that you install from a
marketplace. The goal is that research code across the lab — behavior/rig
control, ephys and imaging analysis, modeling, and statistics — comes out
**reproducible, readable, and fast enough**, and consistent from person to
person.

It's built around two goals:

1. Get your assistant to write code that follows lab practices by default.
2. Have it **explain *why*** as it goes, so you learn the reasoning and start
   choosing these practices on your own — not just following rules.

## Install as a plugin

In Claude Code, add this repo as a marketplace and install the plugin:

```
/plugin marketplace add erlichlab/delab-skills
/plugin install delab-coding-practices@delab
```

The first line registers the `delab` marketplace; the second installs the
`delab-coding-practices` plugin from it. Once installed, the principles skill loads
automatically when you're writing or reviewing lab code, and you get two
commands and two orchestration agents (below).

> **Where the repo lives.** Development happens on GitLab
> (`sainsbury-wellcome-centre/delab/delab-skills`); `erlichlab/delab-skills` on
> GitHub is a mirror, and it's what `/plugin marketplace add` fetches — Claude
> Code's `owner/repo` shorthand resolves to GitHub. Send merge requests to
> GitLab. You can also add a marketplace straight from a local clone:
> `/plugin marketplace add /path/to/delab-skills`.

### Start a session with a workflow

**These are the main entry points.** Pick the one that matches how you are
working, at the *start* of the session — it decides how work gets split up,
written down and reviewed:

- **`/delab-coding-practices:delab-interactive-workflow`** — you are coding in
  VS Code or another IDE and an agent is helping. Pair programming: no issue for
  every change, no review subagent per commit, and the agent explains its
  reasoning as it goes. The principles and language practices still apply in
  full, and anything headed for a merge request still gets an adversarial review
  first.
- **`/delab-coding-practices:delab-agentic-workflow`** — agents are orchestrating
  agents. A PM decomposes the goal into written work items, delegates each to a
  worker in its own checkout, and has a fresh reviewer check the result. Work
  items become GitLab or GitHub issues when a token is available, and files under
  `docs/issues/` when it isn't.

Both load the coding principles themselves, so you don't need to do it
separately. If you start without either, the principles skill still activates on
its own — you just don't get the workflow around them.

### Commands

Two actions you can run at any point, in either workflow. Commands are
namespaced by plugin; the bare `/delab-review` form also works as long as no
other installed plugin claims the name.

- **`/delab-coding-practices:delab-review [path]`** — reviews the current diff
  (or a given path) against the principles and reports violations with the
  principle number and a fix.
- **`/delab-coding-practices:delab-refactor <path>`** — rewrites the target code
  to follow the principles, explaining each change.

### Agents

The plugin ships two subagents with the principles **preloaded**, so the PM
delegates to them without hand-wiring the standards each time:

| Agent | Role | Model | Isolation |
| --- | --- | --- | --- |
| **`delab-coder`** | Implements one work item (TDD for infrastructure, synthetic-data-first for analysis) | `sonnet` | own git worktree |
| **`delab-reviewer`** | Fresh, adversarial correctness and style review, citing principle numbers; reports, never fixes | inherits yours | shared tree |

Workers get their own worktree so several can run at once without fighting over
the branch your working tree has checked out — assume the PI and other agents
are editing in parallel. That worktree is branched from `origin/<default-branch>`,
so a worker cannot see your uncommitted or unpushed work; push first if an item
builds on it, or set `worktree.baseRef` to `head` if you want workers
branching from your local HEAD instead — that one is a *user* setting, so each person sets it for
themselves rather than the lab committing it. Worktree isolation needs a git
repo; without one the worker refuses to start rather than quietly sharing your
tree.

Reviewers deliberately stay in the shared tree, because a worktree would not
contain the work under review. They have no Write or Edit tools but they do have
Bash, so leaving your tree alone is a rule `delab-reviewer` is given, not one its
tools enforce: it is told to read diffs and never check anything out.

Capability goes where it pays: a scoped work item does not need the strongest
model, adversarial review does. Two caveats. `inherit` means your review is only
as strong as the model you are running. And both settings are a request, not a
guarantee — if the named model isn't available to your account, Claude Code
substitutes the nearest one in the family, or falls back to the parent's, and
tells you nothing. Check which model a review actually ran on before trusting a
clean bill of health on anything headed for a paper. To override the agents' own choices
lab-wide, set `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` — plain
`CLAUDE_CODE_SUBAGENT_MODEL` sets a default that an agent naming its own model
ignores.

### Using the guidance outside Claude Code

The skills follow the [Agent Skills](https://agentskills.io/specification) open
standard, so they aren't Claude-only. Codex, Gemini CLI, Cursor and Copilot all
discover skills from `.agents/skills/` — copy the skill directory there in your
project, or into `~/.agents/skills/` to have it everywhere:

```bash
git clone https://github.com/erlichlab/delab-skills.git   # mirror of the GitLab repo
mkdir -p ~/.agents/skills   # without this, cp silently names the skill "skills"
cp -r delab-skills/plugins/delab-coding-practices/skills/delab-coding-practices \
      ~/.agents/skills/
```

Copy each skill directory you want — `delab-coding-practices` for the
principles, plus a workflow skill — and the whole of each, not just `SKILL.md`:
`languages/` and the workflow companions are loaded on demand. Each agent also has its own path (`.gemini/skills/`,
`.cursor/skills/`, `.github/skills/`) and its own precedence rules — see your
agent's docs if you need a per-project override. To update, `git pull` and copy
again; `cp -r` merges, so delete the destination first if you want files removed
upstream to disappear.

> **In Claude Code, use the plugin instead** — it does *not* read
> `.agents/skills/`. See [Install as a plugin](#install-as-a-plugin) above.

For an agent with no skill discovery, paste the raw files in as project rules or
attached context — `SKILL.md` plus the `languages/` file for the language you're
working in:

```
https://raw.githubusercontent.com/erlichlab/delab-skills/main/plugins/delab-coding-practices/skills/delab-coding-practices/SKILL.md
https://raw.githubusercontent.com/erlichlab/delab-skills/main/plugins/delab-coding-practices/skills/delab-coding-practices/languages/python.md
```

The PM / worker / reviewer workflow does not travel as *machinery*: `delab-coder`
and `delab-reviewer` are Claude Code subagents. The skill states the rules as
intent, so another agent can be pointed at
[`delab-agentic-workflow`](plugins/delab-coding-practices/skills/delab-agentic-workflow/SKILL.md)
and follow the same workflow by hand — it's text to read or paste. Its
[`for-humans.md`](plugins/delab-coding-practices/skills/delab-agentic-workflow/for-humans.md)
is the PI's companion guide, not something to hand the agent.

## What's inside

The plugin lives under `plugins/delab-coding-practices/`; the skill and its
supporting files are in
`plugins/delab-coding-practices/skills/delab-coding-practices/`:

- **`SKILL.md`** — the thirteen core principles, stated language-agnostically:
  package/environment management, functional code, keeping I/O, analysis, and
  plotting in separate layers, stating the point of a visualisation first
  (details in `visualisation.md`, practical plotting ideas in `plotting.md`), small single-purpose functions,
  `map`/vectorization over hand-rolled loops, caching expensive results,
  test-driven development, never storing secrets or hard-coded paths, failing
  loudly, comments that explain the present rather than the history,
  optimizing only when needed (parallelizing at the coarsest level), and
  working in short-lived feature branches.
- **`languages/`** — per-language idioms and concrete *before → after*
  examples: `python.md`, `julia.md`, `matlab.md`, `r.md`.
- **[`gitlab-workflow.md`](plugins/delab-coding-practices/skills/delab-coding-practices/gitlab-workflow.md)**
  — the practical branch/MR setup behind principle 13, which both workflows use.

The two workflow skills sit alongside it, and carry everything about *how work
is organized* rather than how code is written:

- **[`delab-agentic-workflow`](plugins/delab-coding-practices/skills/delab-agentic-workflow/SKILL.md)**
  — the project-manager / worker / reviewer roles, work items written down
  before they are built, and reviews done by a fresh agent. Its
  [`for-humans.md`](plugins/delab-coding-practices/skills/delab-agentic-workflow/for-humans.md)
  is the PI-facing companion (set goals, approve complex plans, own
  correctness).
- **[`delab-interactive-workflow`](plugins/delab-coding-practices/skills/delab-interactive-workflow/SKILL.md)**
  — pair programming in an IDE: small steps, explain the reasoning, no issue
  filing, review at the merge request rather than per commit.

The assistant loads `SKILL.md` for the principles and the matching
`languages/<lang>.md` when it knows which language you're working in, and
whichever workflow skill matches how you're working.

## Repository layout

```
delab-skills/
├── .claude-plugin/
│   └── marketplace.json                 # the "delab" marketplace catalog
├── plugins/
│   └── delab-coding-practices/
│       ├── .claude-plugin/plugin.json   # plugin manifest
│       ├── commands/                    # delab-review, delab-refactor
│       ├── agents/                      # delab-coder, delab-reviewer
│       └── skills/
│           ├── delab-coding-practices/  # the principles
│           │   ├── SKILL.md
│           │   ├── gitlab-workflow.md
│           │   ├── plotting.md
│           │   ├── visualisation.md
│           │   └── languages/
│           ├── delab-agentic-workflow/  # agents orchestrating agents
│           └── delab-interactive-workflow/
├── .gitlab/merge_request_templates/     # MR checklist, incl. the review record
├── scripts/check_plugin.py              # validates the layout above
├── .gitlab-ci.yml                       # runs it on pushes and MRs
├── .python-version                      # pinned Python, mirrored in the CI image
├── LICENSE
└── README.md
```

### Checking the layout

The structure above is a contract — JSON that must parse, a `source` path the
loader must find, frontmatter that satisfies the [Agent Skills
spec](https://agentskills.io/specification) (a `name` matching the skill's
directory, a `description` within the 1024-character cap, and YAML an agent can
actually parse — without a description, or with broken YAML, a client skips the
skill and says nothing), and Markdown links that must resolve. None of it is exercised until someone runs `/plugin install` and
nothing appears, so it's checked instead:

```bash
uv run python -m unittest discover -s scripts -p 'test_*.py'   # the checker's own tests
uv run python scripts/check_plugin.py                          # this repo's tree
```

The checker only ever runs against a valid tree, so it cannot catch itself
wrongly accepting a bad one — that's what the tests are for. Standard library
only, no environment to set up, and both run in CI on pushes and merge requests. Run them
before opening a merge request.

### Development

Run the scripts through `uv run` as shown above, never a bare `python3` (the
system one on a lab machine may be too old).

The Python version is pinned in `.python-version` and mirrored in the `image:`
of `.gitlab-ci.yml`, so local runs and GitLab CI behave the same. Bumping the pin is
its own small merge request that changes both files.

## Status

`v3.2`. Coding practices and workflows are separate skills: pick a workflow at
the start of a session, and the principles come with it. All four language
files (Python, Julia, MATLAB, R) are fleshed out, and every skill follows the
Agent Skills standard, so they travel to agents other than Claude Code.
Feedback and contributions from the lab are welcome.

Planned for a later version: a section on scaling analyses to the cluster
(SLURM) — job arrays over sessions/subjects, resource requests, and how it
extends principle 12.

## Credits

Inspired in part by Tim Holy's
[`claude_config`](https://github.com/timholy/claude_config), which serves a
similar purpose for Julia scientific computing. Several ideas here — the
small, focused-rule format, the fail-fast stance, comments that explain the
present rather than the history, synthetic test fixtures, and much of the
Julia guidance — draw on that work.

## Contributing

Keep the principles language-agnostic in `SKILL.md`; put language-specific
tooling and examples in the `languages/` files. Every practice should come with
a short *before → after* pair and a one-line reason it matters. Run
`uv run python scripts/check_plugin.py`, then work on a short-lived branch and open a
merge/pull request (principle 13).
