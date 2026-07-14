# Agent Host Knowledge System

## Overview

This repo packages the `vsckb` VS Code agent plugin: a set of namespaced skills for reading and maintaining the VS Code agent host knowledge base.

The mutable knowledge base lives in `git@github.com:roblourens/knowledge-vscode.git`. This plugin is only the skill runner. When a skill runs in a VS Code workspace, it resolves or creates a workspace-local `.knowledge-vscode/` submodule pointing at the knowledge repo, then reads and writes the knowledge base at that checkout root.

The system is packaged as the **`vsckb` VS Code agent plugin** (under `vsckb/`, in the same Team Kit-style agent plugin format used by `vscode-team-kit`). This repo contains the marketplace metadata, plugin manifest, bootstrap script, and skills (`explore`, `plan`, `implement`, `finalize`, `reconcile`, `interface-planner`, `help`) which manage the lifecycle of planning, implementing, documenting, and validating. Installing the plugin registers the skills under the `vsckb` namespace in VS Code (e.g. `vsckb:plan`, `vsckb:implement`).

---

## Knowledge Repo Structure

The knowledge repo is `git@github.com:roblourens/knowledge-vscode.git`. Its structure:

```
knowledge-vscode/
├── index.md
├── readme.md
├── docs/
│   ├── agent-host-protocol.md
│   ├── agent-host-session-handler.md
│   └── ...
├── changes/
│   ├── 2026-04-15-session-reconnect/
│   │   └── summary.md
│   └── ...
├── plan/
│   ├── 2026-04-15-session-reconnect/
│   │   ├── knowledge-gaps.md
│   │   ├── _plan_current.d.ts
│   │   └── _plan_proposed.d.ts
│   └── ...
```

### `index.md`

The top-level entry point. Provides general context about the agent host subsystem: what it is, where it lives in the VS Code codebase, the major architectural layers, and a brief description of each doc and change entry with links. An agent starting a session should read this file first to orient itself.

**Retrieval:** For now, retrieval is intentionally simple — `index.md` plus keyword/search through `docs/` is the whole story. Each doc entry in `index.md` should include a one-line description rich enough that keyword search finds it, plus a `Covers:` listing of the VS Code paths it concerns. If the knowledge base grows large enough that this stops being enough, we can add tags, embeddings, or a smarter retrieval skill later.

### `docs/`

Each file covers **one component or concern** within the agent host. "Component" is deliberately loose — it can be:

- a single file,
- a single class within a file,
- a folder or coherent set of files that work together,
- or a cross-cutting concern (a protocol, a lifecycle, a pattern).

The rule of thumb: a doc should have a small, declarable set of paths in the VS Code repo that it is *primarily* concerned with. If you can't list them in a sentence or two, the doc is probably trying to cover too much and should be split.

Each doc:

- Declares the VS Code paths it primarily covers (in a frontmatter block or a `Covers:` line near the top), so `reconcile` knows which Git history to diff against.
- Describes what the component is and what it does.
- Explains how to work with it — key files, entry points, patterns to follow.
- Describes how it relates to other components, with cross-references to other docs.
- References specific files, classes, and functions in the VS Code repo by path. These references are what `reconcile` validates.
- Has a **`## Debt & gotchas` section** between the body and the changelog, capturing things to revisit and load-bearing weirdness to preserve. Two entry types:
  - **`gotcha`** — something is the way it is on purpose; if you touch it, do Y. Presumed permanent.
  - **`debt`** — something looks wrong, could be cleaned up, or needs revisiting. Resolved when fixed.
  Each entry is one bullet line: `- **<kind>** (YYYY-MM-DD, <file:symbol>) — <description>`.
- Ends with a **changelog section**: a reverse-chronological list of entries, each with a date, Git SHA, and short description of what changed in the component or in this doc's understanding of it. Insert new entries as the first bullet, above same-day entries and older entries; if backfilling an older entry, place it in date-sorted position.

**Cross-linking between docs:** Use plain Markdown links with relative paths (e.g., `[state sync protocol](./state-sync-protocol.md)`). Mention related docs inline where they're relevant rather than collecting them into a separate "See also" section. `index.md` is the only place that tries to be exhaustive about what exists.

**Every new doc starts with an initial changelog entry** — there is no doc without a baseline. The SHA used for that initial entry depends on context:

- If the doc is describing existing state in the VS Code repo, use the current HEAD of `origin/main`.
- If the doc is describing something that's part of an in-flight change, use the current HEAD of whatever branch is checked out, even if it's a feature branch.

The changelog SHAs reference whatever commit was HEAD on the working branch at the time the entry was written. They serve as approximate anchors for "around when did this understanding change" and as the baseline `reconcile` diffs against.

Docs describe how things *are* and *why*, not how they *should be*. Prescriptive how-to-work-with-this-component notes belong in the relevant doc itself — there's no separate task-guide layer.

`docs/design-principles.md` is the top-level exception: it captures durable Agent Host design values and agent-behavior guidance that apply across component docs. Skills read it during orientation so future agents apply the same protocol/domain judgment under ambiguity.

### `changes/`

A log of completed work. One subfolder per significant conversation or feature, named with a date prefix and a short description (e.g., `2026-04-15-session-reconnect/`). Each contains a `summary.md` that records what was done, key decisions, what went wrong or was misunderstood, and what was learned. Append-only history.

### `plan/`

Ephemeral session artifacts. Each session gets its own subfolder named `YYYY-MM-DD-short-description/`. **The session that owns the slug is the only writer for that folder.** Concurrent sessions in other VS Code windows write to disjoint slugs and never collide. Copilot's built-in plan mode owns prose plans and tasks; this folder holds `knowledge-gaps.md` plus optional interface-planner snapshots. When `finalize` runs, the meaningful gaps are distilled into a `changes/` entry and possibly updates to `docs/`, and the session's `plan/` subfolder is removed.

`knowledge-gaps.md` is a proactive log, not a retrospective diary. An agent appends a gap when it discovers missing, wrong, or hard-to-find Agent Host knowledge that caused wasted time, unnecessary work, or a wrong turn. Ordinary coding mistakes, transient tooling failures, and unrelated facts do not belong there.

---

## Skills

These skills ship as part of the `vsckb` VS Code agent plugin in this repo, in the same Team Kit-style format used by `vscode-team-kit`. The repo-level `marketplace.json` points to `./vsckb/` as the plugin root. Installing the plugin registers the skills under the `vsckb` namespace, so they show up grouped in VS Code as `vsckb:plan`, `vsckb:implement`, etc.

Each skill resolves the knowledge root from the workspace where the user is working. If the workspace is already the knowledge repo, `KNOWLEDGE_REPO` is the workspace root. Otherwise, `KNOWLEDGE_REPO` is `.knowledge-vscode/`, a submodule checkout of `git@github.com:roblourens/knowledge-vscode.git`. The shared init helper lives at `vsckb/scripts/init-knowledge-checkout.sh`; skills run it before reading or writing knowledge. The parent workspace is expected to git-ignore `.knowledge-vscode` and `.gitmodules` from its root, so the helper does not edit ignore or exclude files.

### Write boundaries

The whole concurrency story is enforced by two simple rules:

1. **`explore`, `plan`, `implement`, and `interface-planner` only ever write to `plan/<SESSION_SLUG>/`.** Never to `docs/`, `changes/`, `index.md`, or another session's plan folder. The normal session artifact is `knowledge-gaps.md`; `interface-planner` also writes declaration snapshots.
2. **`finalize` and `reconcile` are the only skills that write outside `plan/<slug>/`**. `reconcile` writes and may commit on a knowledge session branch. `finalize` is the only skill that merges that branch to `main` and pushes `main`.

That's it. Concurrent sessions are safe because they touch disjoint slugs and branches, and publishing is serialized through `finalize` and `origin/main`.

### `explore`

**Purpose:** Answer questions about how the agent host works, or iterate on an idea, with knowledge docs and source loaded as context. Remains read-only unless a proactive session gap needs recording.

**Behavior:**

1. Read `index.md` and any `docs/` whose `Covers:` overlaps with the question.
2. Read the relevant source — docs are a starting point, not a substitute for the code.
3. Answer concretely, citing specific functions, types, and source files. If iterating on an idea, surface trade-offs and prior art in the codebase.
4. If reusable missing or misleading knowledge is discovered, create the session branch/folder on the first gap and append it to `plan/<slug>/knowledge-gaps.md`. Otherwise leave the knowledge checkout untouched. Write no plans, docs, changes, or code.
5. If an explore-only session recorded a gap, direct the user to `finalize` so it is applied and published.

### `plan`

**Purpose:** Augment Copilot's built-in plan mode with relevant knowledge context.

**Behavior:**

1. Generate or reuse a `SESSION_SLUG = YYYY-MM-DD-short-description` and initialize `plan/$SESSION_SLUG/knowledge-gaps.md`.
2. Read `index.md`, `docs/design-principles.md`, relevant component docs, recent change narratives, and source implicated by the request.
3. Revisit the knowledge base as new concerns emerge instead of treating orientation as a one-time pass.
4. Append a gap immediately when missing or misleading knowledge causes wasted work.
5. Return to Copilot's normal plan-mode workflow for clarification, planning, presentation, and refinement.

The skill never creates `plan.md` or `tasks.md`; there is only one plan, owned by Copilot's built-in planning mechanism.

### `implement`

**Purpose:** Implement a planned change, or implement directly from a prompt.

**Behavior:**

1. Reuse the `SESSION_SLUG` from the earlier `plan` (or pick/create one) and initialize `knowledge-gaps.md`.
2. Follow Copilot's built-in plan if one exists; do not create a second plan or task file in the knowledge repo.
3. Read relevant knowledge docs before starting and revisit them as new concerns emerge.
4. Implement in the VS Code worktree as normal, appending reusable knowledge gaps immediately when they cause wasted work.

This skill is deliberately lightweight. It's the normal agent coding workflow, augmented by reading knowledge context first.

### `finalize`

**Purpose:** Capture what was learned in this session, then commit the knowledge session branch, merge it to `main`, and push `main`.

**Behavior:**

1. Verify the knowledge branch has no other in-flight edits that don't belong to this session.
2. `git fetch origin main` and `git rebase --autostash origin/main` on `knowledge/<slug>`. If the rebase fails (concurrent finalize touched the same docs), stop and surface the conflict.
3. Read the proactively maintained `knowledge-gaps.md` and map each useful entry to a `gotcha:`/`debt:` entry, doc body update, new doc, or `changes/` summary. Do not reconstruct gaps from the conversation at finalize.
4. Update affected files in `docs/`: revise descriptions, update cross-references, update `## Debt & gotchas`, insert a changelog entry at the top with today's date and the current HEAD SHA of the VS Code working branch.
5. Create new docs if needed; update `index.md` to list them.
6. Remove the session's `plan/$SESSION_SLUG/` subfolder.
7. Write `changes/$SESSION_SLUG/summary.md` (with the mandatory **What went wrong or was misunderstood** section).
8. `git add -A && git commit -m "<title from summary>"`, checkout `main`, `git pull --rebase origin main`, fast-forward merge `knowledge/<slug>`, then `git push origin main`. If `main` advanced, rebase the session branch and retry once.

`finalize` is the only place that publishes work for a session. Earlier skills may leave uncommitted edits or commits on `knowledge/<slug>`, but `main` only moves during `finalize`. To amend, edit the knowledge repo directly and make a follow-up commit.

### `reconcile`

**Purpose:** Detect drift between the knowledge docs and the current VS Code codebase, and **update the docs in place** to match.

**Key idea:** Each doc has a baseline anchor — the most recent changelog entry's SHA (and date). Reconciliation works by looking at what has changed in the VS Code repo *since* that baseline and asking whether any of those changes touch what the doc describes. If nothing relevant changed, the doc is presumed still accurate and is not re-read in detail.

**Behavior:**

1. Create or reuse a `knowledge/<slug>` branch, then rebase it on `origin/main`.
2. For each doc, read `Covers:` and the latest changelog entry to get a baseline SHA.
3. Compute the set of VS Code commits between each doc's baseline SHA and `origin/main`.
4. For docs with no overlap, bump the changelog SHA in place (no body changes) — the doc is presumed current. This is what makes the next reconcile cheap.
5. For docs with overlap, drill in: read the changed code and commits, update the doc body, revisit `## Debt & gotchas`, insert a changelog entry at the top.
6. Mechanical pass for any references to deleted/renamed/moved files or symbols, regardless of baseline.
7. Commit the result on the knowledge branch. Run `finalize` when ready to merge and push it.

### `interface-planner`

**Purpose:** Plan a refactor by extracting current TypeScript interfaces into a `.d.ts` snapshot, iterating on a proposed `.d.ts` shape, and opening a side-by-side diff for review. Writes only under `plan/$SESSION_SLUG/`. Doesn't commit.

### `help`

**Purpose:** Explain the plugin and the workflow to the user.

---

## Workflow

A typical session:

1. Open VS Code in the VS Code repo (or any worktree of it).
2. Start a chat session and ask the agent to plan or implement.
3. The first knowledge skill runs `vsckb/scripts/init-knowledge-checkout.sh` to create or reuse `.knowledge-vscode/` as a submodule. The parent workspace's root ignore config keeps `.knowledge-vscode` and `.gitmodules` out of normal commits.
4. For larger work, the agent uses Copilot's built-in plan mode and invokes `plan` to add knowledge context; for smaller work it jumps straight to `implement`.
5. Do the work. The agent reads relevant docs as needed and appends reusable gaps to `plan/<slug>/knowledge-gaps.md` when they occur.
6. Run `finalize` to capture what was learned, update the docs, write a `changes/` entry, merge the knowledge branch to `main`, and push.

Periodically (e.g., weekly, or after a batch of teammates' PRs land):

7. Run `reconcile` to update stale docs against the current VS Code codebase on a knowledge branch, then run `finalize` to publish it.

---

## Design Decisions

**Why a separate repo, not gitignored files in the VS Code repo:** Gitignored files aren't version-controlled. The knowledge base needs its own history, branching, and the ability to be shared later without touching the VS Code repo.

**Why a workspace-local submodule instead of writing inside the installed plugin:** Globally installed skills should be stable and reusable across workspaces. The mutable knowledge state belongs with the workspace session that is using it, so each workspace gets `.knowledge-vscode/` as a submodule checkout of the knowledge repo. The init helper centralizes the Git setup, relies on the parent workspace's root ignore config for `.knowledge-vscode` and `.gitmodules`, and unstages parent metadata after `git submodule add`, keeping the parent worktree clean while preserving a real Git checkout for the knowledge base.

**Why mostly flat `docs/` instead of mirroring the VS Code repo's directory structure:** The VS Code repo is deep and complex. Mirroring it would create empty directories, hard-to-find files, and maintenance overhead, and it would also force each doc to live at one canonical location even though many docs cut across the tree. Flat files with descriptive names, declared `Covers:` paths, and cross-references in `index.md` are easier to browse and maintain.

**Why `changes/` is separate from `docs/`:** Docs are mutable descriptions of the current state. Changes are an immutable log of what happened. They serve different purposes: docs answer "how does this work?" and changes answer "why is it this way?" and "what was tried?"

**Why drift detection is driven by the VS Code Git history, not by re-reading every doc:** The naive approach — read each doc, re-read every code reference, compare — is expensive and scales badly. The Git history is the cheaper signal: if nothing in the VS Code repo has changed in the area a doc describes since that doc's baseline, the doc is presumed still accurate.

**Why debt and gotchas live per-doc instead of in a standalone debt doc:** A standalone debt doc rots quickly because nothing forces you to revisit it when the related code changes, and it duplicates context that already lives in the doc. Per-doc entries are loaded automatically whenever an agent reads the doc, and `reconcile` can validate `debt:` entries against the code in the same pass that validates the rest of the doc. Cross-cutting items get a short pointer in `index.md`.

**Why `finalize` is the publish gate:** Exploration, planning, and implementation can leave the proactive gap log or interface snapshots on `knowledge/<slug>` so the session has durable state without moving published knowledge. `finalize` is the intentional checkpoint that applies those gaps, writes the change summary, updates docs, merges the branch to `main`, and pushes. If a finalize is wrong, the user edits the repo directly and makes a follow-up commit.

**Why gaps are recorded proactively instead of reconstructed at finalize:** The moment a wrong assumption or missing fact causes wasted work is when its cause, impact, and useful documentation home are clearest. A retrospective pass over a long conversation is both less accurate and more likely to miss the small facts that would have saved the next session time.

**Why changelog SHAs reference the working branch, not the merge commit:** Recording the merge-to-main SHA would require coming back to the knowledge repo after the PR merges, which adds friction and will be forgotten. The working branch SHA is good enough — it anchors the entry in time, gives drift detection a baseline to diff against, and can be correlated with a PR if needed.
