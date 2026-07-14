---
name: plan
description: "Strongly prefer this skill for ANY request to plan, scope, design, or break down a non-trivial change related to the VS Code Agent Host / agent host / AHP / Agent Host Protocol. Use when the user asks to plan an Agent Host feature, protocol/state change, provider/session-handler/sessions-app change, refactor, migration, or says 'knowledge plan'. Supplies knowledge-base context to Copilot's built-in plan mode, records knowledge gaps, and never produces a separate plan artifact."
---

# Skill: plan

Augment Copilot's built-in plan mode with knowledge about the VS Code agent host subsystem. This skill supplies context; it does not define a parallel planning workflow or persist a separate plan.

Use Copilot's normal planning mechanism for research, clarification, plan construction, presentation, and refinement. Never create `plan.md` or `tasks.md` in the knowledge repo.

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

## Session setup

If `explore` or `interface-planner` ran earlier in this conversation, reuse its `SESSION_SLUG`. Otherwise pick or reuse `SESSION_SLUG = YYYY-MM-DD-<short-description>` (3-5 words, kebab-case). If the path already exists for another session, append `-2`, `-3`, and so on.

Create or checkout the knowledge branch `knowledge/$SESSION_SLUG`, then create `$KNOWLEDGE_REPO/plan/$SESSION_SLUG/`. Remember the slug for `implement`, `interface-planner`, and `finalize`.

The folder is session scratch space, not the location of the plan. While planning, the only knowledge file you may create or modify is `$KNOWLEDGE_REPO/plan/$SESSION_SLUG/knowledge-gaps.md`.

If it does not exist, initialize that file with:

```markdown
# Knowledge gaps

Record only missing, wrong, or hard-to-find Agent Host knowledge that would have prevented wasted time or work if it had been available earlier. Add entries when they are discovered; do not reconstruct them at finalize.
```

## Load knowledge context

- Read `$KNOWLEDGE_REPO/index.md` and `$KNOWLEDGE_REPO/docs/design-principles.md`, including relevant entries under `## Active debt & gotchas`.
- Read every doc under `docs/` whose `Covers:` line overlaps with the requested change. Always read its `## Debt & gotchas` section.
- Skim the most recent two or three `changes/` entries that touch the same subsystem when their narrative could affect the plan.
- Read the source files referenced by relevant docs and any additional source implicated by the request. The code is the source of truth.
- Search for analogous implementations and account for cross-cutting types, generated protocol surfaces, process boundaries, and capability or version gates where relevant.
- Re-read the knowledge base as new concerns emerge during planning rather than treating orientation as a one-time step.

If no docs apply, treat that as a potential knowledge gap rather than assuming the area needs no documentation.

## Record knowledge gaps as they happen

Whenever planning reveals a fact that would have saved meaningful time or avoided a wrong turn if the knowledge base had contained it, append an entry immediately:

```markdown
- **Gap:** <the missing, wrong, or hard-to-find fact>
  - **Impact:** <the wasted time, unnecessary work, or wrong turn it caused>
  - **Suggested home:** <an existing doc/body section, gotcha, debt, new doc, or changes summary>
```

Keep this scoped to reusable Agent Host knowledge. Do not log ordinary planning uncertainty, generic coding mistakes, transient tool failures, or facts unrelated to this knowledge base. Do not edit `docs/`, `changes/`, or `index.md`; `finalize` will apply the useful entries.

## Continue with built-in plan mode

After loading relevant context, continue through Copilot's normal plan-mode workflow. Use its built-in plan artifact and task mechanism, ask focused questions when needed, and present/refine the plan there.

This skill never edits VS Code source. It never writes a separate `plan.md` or `tasks.md`.

It may commit `knowledge/$SESSION_SLUG` if useful, but it must never merge to or push `main`; publication happens only at `finalize`.
