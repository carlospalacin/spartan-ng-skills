# Spartan Angular UI Skills

Claude Code skills for the [Spartan Angular UI](https://www.spartan.ng) ecosystem. These skills teach AI assistants how to correctly use Spartan components — Brain/Helm patterns, composition rules, styling conventions, and Angular best practices.

## What This Is

Skills are markdown files that Claude Code loads to enforce conventions and guide AI behavior when working with Spartan components. They work independently or alongside the [spartan-ng-mcp](https://github.com/aurora/spartan-ng-mcp2) server.

## Installation

Copy the `.claude` directory into your Angular project root:

```bash
# From this repo
cp -r .claude /path/to/your-angular-project/

# Or use the MCP tool (if spartan-ng-mcp is configured)
# The spartan_install_skills tool copies these files automatically
```

Your project should look like:

```
your-angular-project/
├── .claude/
│   └── skills/
│       └── spartan/
│           ├── SKILL.md
│           ├── mcp.md
│           ├── cli.md
│           ├── customization.md
│           └── rules/
│               ├── brain-helm.md
│               ├── composition.md
│               ├── styling.md
│               ├── forms.md
│               ├── icons.md
│               └── directives.md
├── src/
├── angular.json
└── package.json
```

## What's Included

### Main Skill (`SKILL.md`)

- Principles for working with Spartan
- Component selection matrix
- Workflow guide (discover → install → verify)
- Links to all rule files

### Rule Files (`rules/`)

| File | Coverage |
|------|----------|
| `brain-helm.md` | Brain vs Helm selection, hostDirectives, CDK-based components |
| `composition.md` | Dialog/Card/Tabs patterns, overlay selection, component-vs-markup |
| `styling.md` | Semantic tokens, CVA variants, `hlm()`, `classes()`, spacing |
| `forms.md` | HlmField system, Angular Reactive Forms, form control guide |
| `icons.md` | ng-icon + hlm directive, sizing, icon imports |
| `directives.md` | Signals, standalone, `@if/@for`, `inject()`, OnPush, imports |

### References

| File | Coverage |
|------|----------|
| `mcp.md` | MCP server tools, resources, prompts documentation |
| `cli.md` | Nx generators, npm install, migration tools |
| `customization.md` | Theming, CSS variables, Tailwind preset, dark mode |

### Evaluations (`evals/`)

5 test cases covering: settings form, dashboard, profile dialog, data table, multi-step wizard.

## Works With

- **Without MCP**: Skills provide rules and patterns. AI uses them to write correct Spartan code based on its training knowledge.
- **With MCP**: Skills + MCP tools = full workflow. AI discovers components via MCP, then applies skill rules when writing code.

## Updating

Pull the latest version and re-copy the `.claude` directory to your projects.
