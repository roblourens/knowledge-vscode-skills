---
name: implement
description: "Strongly prefer this skill for ANY coding or implementation request related to the VS Code Agent Host / agent host / AHP / Agent Host Protocol. Use when the user asks to implement, fix, wire up, refactor, test, or work on Agent Host protocol/state, local or remote hosts, Copilot provider, session handler, sessions providers, or a planned task; also use for 'knowledge implement'. Loads relevant knowledge context, follows the built-in plan when one exists, and proactively records knowledge gaps."
---

# Skill: implement

Implement a change to the VS Code agent host, augmented by prior knowledge from the knowledge repo. This skill is deliberately lightweight — it's the normal agent coding workflow with knowledge context loaded up front.

## Knowledge checkout bootstrap

The installed `vsckb` plugin is only the skill runner. The mutable knowledge base lives in a workspace-local checkout of `git@github.com:roblourens/knowledge-vscode.git`, with `index.md`, `docs/`, `plan/`, and `changes/` at the checkout root.

Before reading or writing knowledge, resolve paths from the current workspace, not from this installed `SKILL.md`:

- `VSCODE_REPO` is `git rev-parse --show-toplevel` for the workspace where the user is working.
- `VSCODE_BRANCH` is `git -C "$VSCODE_REPO" branch --show-current`.
- `KNOWLEDGE_REMOTE` is `git@github.com:roblourens/knowledge-vscode.git`.
- `KNOWLEDGE_REPO` is normally `$VSCODE_REPO/.knowledge-vscode`, a git submodule checkout of `KNOWLEDGE_REMOTE`.

If `$VSCODE_REPO` itself is the knowledge repo (it has `index.md`, `docs/`, `plan/`, and `changes/`, and its `origin` URL matches `KNOWLEDGE_REMOTE` or the equivalent HTTPS URL), use `$VSCODE_REPO` as `KNOWLEDGE_REPO` and do not create a nested submodule.

Otherwise, before reading or writing:

1. Resolve `PLUGIN_ROOT` as the directory two levels up from this installed `SKILL.md`.
2. Run `"$PLUGIN_ROOT/scripts/init-knowledge-checkout.sh" "$PWD"`.
3. Use the `VSCODE_REPO`, `KNOWLEDGE_REPO`, and `KNOWLEDGE_REMOTE` values printed by the script for the rest of the skill.

The helper creates or reuses `.knowledge-vscode`, runs `git submodule add -f` when needed, unstages `.gitmodules` and `.knowledge-vscode` after creation, and fetches the knowledge remote. The parent workspace is expected to git-ignore `.knowledge-vscode` and `.gitmodules` from its root; the helper does not edit ignore or exclude files.

## Write boundary in the knowledge repo

While implementing, the only files you may create or modify in the knowledge repo are under `$KNOWLEDGE_REPO/plan/$SESSION_SLUG/`. Do not touch `docs/`, `changes/`, `index.md`, or other sessions' `plan/` folders. Doc updates and history entries happen at `finalize`. Concurrent sessions write to disjoint slugs.

## Workflow

### 1. Pick up or create the session slug

If `explore`, `plan`, or `interface-planner` ran earlier in this conversation, reuse the `SESSION_SLUG` it created. Otherwise:

- If the user is resuming work and tells you the slug, use it.
- If exactly one folder under `$KNOWLEDGE_REPO/plan/` looks like this session's, use it.
- Otherwise generate one: `SESSION_SLUG = YYYY-MM-DD-<short-description>`. If that path already exists, append `-2`, `-3`, etc. until free.

After determining `SESSION_SLUG`, create or reuse the session branch in the knowledge checkout before writing: `knowledge/$SESSION_SLUG`. If the branch exists locally, check it out. If `origin/knowledge/$SESSION_SLUG` exists, check it out with tracking. Otherwise create it from `origin/main`.

Then create the session folder if needed: `mkdir -p "$KNOWLEDGE_REPO/plan/$SESSION_SLUG"`.

Initialize `$KNOWLEDGE_REPO/plan/$SESSION_SLUG/knowledge-gaps.md` if it does not exist:

```markdown
# Knowledge gaps

Record only missing, wrong, or hard-to-find Agent Host knowledge that would have prevented wasted time or work if it had been available earlier. Add entries when they are discovered; do not reconstruct them at finalize.
```

### 2. Load context

Read `$KNOWLEDGE_REPO/index.md` and `$KNOWLEDGE_REPO/docs/design-principles.md` before choosing implementation shape. The principles doc is agent-behavior guidance: apply it when the code and component docs leave more than one plausible path.

If Copilot's built-in plan mode ran earlier in the conversation, follow that plan using the normal planning/task mechanism. Do not create or maintain `plan.md` or `tasks.md` in the knowledge repo.

Identify which docs in `$KNOWLEDGE_REPO/index.md` overlap with the user's request and read them before starting. Re-read relevant docs as new concerns emerge, and skim the most recent two or three `changes/` entries that touch the same subsystem.

### 3. Implement

Edit files in `$VSCODE_REPO`, run tests, iterate. Re-read the relevant docs (including any prescriptive how-to-work-with-this notes inside them) whenever you hit a recurring concern.

If implementation reveals a fact that would have saved meaningful time or avoided a wrong turn if the knowledge base had contained it, append it immediately to `knowledge-gaps.md`:

```markdown
- **Gap:** <the missing, wrong, or hard-to-find fact>
  - **Impact:** <the wasted time, unnecessary work, or wrong turn it caused>
  - **Suggested home:** <an existing doc/body section, gotcha, debt, new doc, or changes summary>
```

Write entries when the gap is discovered, not in a batch at the end. Keep them scoped to reusable Agent Host knowledge. Do not log ordinary implementation bugs, generic coding mistakes, transient tool failures, or unrelated facts unless knowledge-base guidance could realistically have prevented the wasted work.

Do not fix knowledge docs during implementation. `finalize` will decide whether each entry belongs in a doc body, `gotcha`, `debt`, new doc, or the change summary.

### 4. Stop at "implementation complete"

This skill does not merge to `main`, push `main`, or finalize. It may commit the knowledge session branch if useful, but uncommitted session edits are also fine. When the user is satisfied with the implementation, they (or the agent at their direction) run `finalize` to roll learnings back into the knowledge repo, merge the session branch to `main`, and push.

## Privacy: don't leak the knowledge repo into source

The knowledge repo is **private to the user**. Other contributors to the VS Code repo do not have access to it.

When writing code, comments, commit messages, PR descriptions, or any other artifact that lands in the public VS Code repo, **never reference**:

- The knowledge repo by name or path (e.g. `knowledge-vscode`, `$KNOWLEDGE_REPO`).
- Any doc inside it (e.g. `docs/agent-host-topology.md`, `docs/agent-host-sessions-providers.md`).
- Concepts whose only home is the knowledge repo (e.g. "agent-host topology", "well-known property names" as a knowledge-repo doc heading) phrased in a way that implies a doc the reader can look up.

Instead, inline whatever context the source code needs. If you'd otherwise want to write *"see docs/X.md for the broader story"*, replace it with a self-contained explanation in the code.

This applies the same way to `plan` and `finalize` outputs that land in the public repo. Files inside the knowledge repo itself (`plan/<session>/knowledge-gaps.md`, `docs/*.md`, `changes/*.md`) are private and may freely cross-reference each other.
