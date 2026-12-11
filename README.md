# ctrlman-skills

A curated collection of reusable AI agent skills, workflows, and instructions designed for **Claude**, **Codex**, and **Antigravity**.

Each skill is self-contained and structured for easy symlinking or copying into your local agent environment.

## Repository Structure

```text
ctrlman-skills/
├── README.md
├── LICENSE
├── claude-skills/          # Skills formatted for Claude Code / Claude Desktop
│   └── <skill-name>/
│       ├── SKILL.md        # Core instructions & YAML frontmatter
│       ├── references/     # Optional supporting docs & schemas
│       └── scripts/        # Optional helper scripts
├── codex-skills/           # Skills formatted for OpenAI Codex CLI
└── antigravity-skills/     # Skills formatted for Antigravity
```

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/sam-ctrlman/ctrlman-skills.git
cd ctrlman-skills
```

### 2. Install a skill

Symlink (recommended for easy updates via `git pull`) or copy the skill folder into your agent's local skills directory.

**Claude Code**

```bash
# Symlink a single skill
ln -s "$(pwd)/claude-skills/<skill-name>" ~/.claude/skills/<skill-name>
```

**Codex / Antigravity**

Copy or symlink the target folder from `codex-skills/` or `antigravity-skills/` into your tool's configured skills directory.

> **Updating:** If you used symlinks, run `git pull` inside `ctrlman-skills/` to update all installed skills at once.

## Available Skills

| Skill | Platform | Description |
| :--- | :--- | :--- |
| `skill-name` | Claude | *Short description of what this skill does and when it triggers.* |

## Contributing

Feel free to open an issue or submit a pull request to improve existing skills or add new ones. Keep each skill focused, self-contained, and documented with clear trigger conditions.

## License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.
