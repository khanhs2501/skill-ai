# skill-ai

Collection of reusable **AI Agent Skills** following the open `SKILL.md` standard (compatible with Antigravity, Claude Code, Cursor, Codex, and other agent tools).

## Available Skills

| Skill | Path | Description |
| :--- | :--- | :--- |
| **`human-writing`** | [`skills/human-writing`](./skills/human-writing/SKILL.md) | Write and rewrite Vietnamese & English text to sound like an authentic human author—eliminating AI clichés, robotic symmetry, translation-style phrasing, and flat sentence rhythm. |

## Repository Structure

```text
skill-ai/
├── README.md
└── skills/
    └── <skill-name>/
        ├── SKILL.md           # Main skill definition (YAML frontmatter + workflow)
        ├── references/        # Detailed guides & checklists loaded on demand
        ├── scripts/           # Optional helper scripts
        └── templates/         # Optional reusable templates
```

## How to Use

### Option 1: Copy into a project workspace
Copy any skill folder into your project's `.agents/skills/` directory (or `.claude/skills/` / `.cursor/skills/` depending on your tool):

```bash
cp -r skills/human-writing /path/to/your-project/.agents/skills/
```

### Option 2: Install globally (Antigravity)
Copy the desired skill directory into `~/.gemini/config/skills/` so it is available across all workspaces.

### Option 3: Install via `skills` CLI
```bash
npx skills add khanhs2501/skill-ai
```
