# OpenClaw Skills Catalog

A small catalog of OpenClaw-ready skills published from this workspace.

## Included skills

### 1. antigravity-llm-ui
Repo:
- <https://github.com/ansonhsu-ai/antigravity-llm-ui-skill>

Release:
- <https://github.com/ansonhsu-ai/antigravity-llm-ui-skill/releases/tag/v0.1.0>

Artifact:
- `antigravity-llm-ui.skill`

What it does:
- Uses Antigravity **Open Agent Manager** as the execution path
- Supports UI-based LLM workflows
- Validates focus, half-width input mode, prompt sending, and result verification
- Works for both file-edit tasks and browser tasks

Preview:
- `assets/antigravity-llm-ui-preview.svg`

---

### 2. openclaw-incident-report-skill
Repo:
- <https://github.com/ansonhsu-ai/openclaw-incident-report-skill>

Release:
- <https://github.com/ansonhsu-ai/openclaw-incident-report-skill/releases/tag/v0.1.0>

Artifact:
- `openclaw-incident-report-skill.skill`

What it does:
- Generates Taiwan-format incident report documents
- Enforces local sanitization before any LLM processing
- Supports `.docx` generation with a privacy-first workflow
- Masks emails, phone numbers, IPs, UUIDs, API keys, tokens, passwords, credentials, and related sensitive values

Preview:
- `assets/openclaw-incident-report-skill-preview.svg`

---

## Suggested install flow

### Option A: install from release artifact
Download the `.skill` file from the release page and install it with your preferred OpenClaw skill workflow.

### Option B: copy local skill folder
Copy the skill folder into your local OpenClaw skills directory:

```bash
mkdir -p ~/.openclaw/workspace/skills/<skill-name>
rsync -a ./<skill-folder>/ ~/.openclaw/workspace/skills/<skill-name>/
```

## Notes

This catalog repo is intended as a lightweight index and distribution hub for published OpenClaw skills.
