# knowledge-vscode-skills

This repo packages the `vsckb` VS Code agent plugin for the VS Code Agent Host knowledge base.

The mutable knowledge base lives in `git@github.com:roblourens/knowledge-vscode.git`. The plugin in this repo provides the skills that create or reuse a workspace-local `.knowledge-vscode/` checkout, augment Copilot's built-in planning with knowledge context, record knowledge gaps as work proceeds, finalize learnings, and reconcile documentation drift.

## Layout

```text
knowledge-vscode-skills/
├── marketplace.json
└── vsckb/
    ├── .plugin/plugin.json
    ├── readme.md
    ├── scripts/init-knowledge-checkout.sh
    └── skills/
        ├── explore/SKILL.md
        ├── plan/SKILL.md
        ├── implement/SKILL.md
        ├── finalize/SKILL.md
        ├── reconcile/SKILL.md
        ├── interface-planner/SKILL.md
        └── help/SKILL.md
```
