# Install

[← back to README](../README.md)

## One command

```bash
npx skills add VitruvianBrain/annual-report-red-flags
```

Useful flags: `-g` (global), `-a claude-code -a cursor`, `--copy`, `--list`.

> **Private repo:** until public, the machine needs access to clone `VitruvianBrain/annual-report-red-flags`. Use the local script if you already have the clone.

## Local install

```bash
git clone https://github.com/VitruvianBrain/annual-report-red-flags.git
cd annual-report-red-flags
bash tools/install-skill.sh
```

Copies `skills/annual-report-red-flags/` → `~/.claude/skills/annual-report-red-flags/`. Override with `SKILLS_DIR=...`.

## Claude.ai

Zip the `skills/annual-report-red-flags` folder → Settings → Capabilities → Skills → upload.

## Codex

```bash
npx skills add VitruvianBrain/annual-report-red-flags -a codex -g
```

Keep the YAML `description` on one line (≤600 chars).

## Manual

```bash
mkdir -p ~/.claude/skills/annual-report-red-flags
cp skills/annual-report-red-flags/SKILL.md ~/.claude/skills/annual-report-red-flags/SKILL.md
```
