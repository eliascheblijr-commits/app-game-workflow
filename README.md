# app-game-workflow

An Agent Skill defining an end-to-end, AI-directed production workflow for building **Android apps** (Kotlin + Jetpack Compose + Room), **self-hosted Go ARM64 backends**, and **Godot 4.8 Android games** without writing code manually.

## What's Inside

- [`SKILL.md`](./SKILL.md) — Core 5-stage App pipeline (`Idea → Architecture → Design → Build → Test & Ship`) and 7-stage Godot Game pipeline (`Core Loop → Architecture → Graybox → Vertical Slice → Content Scale-Up → Juice → Playtest & Release`) with strict approval gates and tool routing.
- [`references/full-playbook.md`](./references/full-playbook.md) — Full tool stack audit, slash command cheat sheet, beginner 2D game guardrails, and stage starter prompts.

## Installation

### Via Skills CLI
```bash
npx skills add eliascheblijr-commits/app-game-workflow
```

### Manual Install (Antigravity Global Skill)
Clone into your global skills directory:

```bash
# Windows (PowerShell)
git clone https://github.com/eliascheblijr-commits/app-game-workflow.git "$HOME\.gemini\config\skills\app-game-workflow"

# macOS / Linux
git clone https://github.com/eliascheblijr-commits/app-game-workflow.git ~/.gemini/config/skills/app-game-workflow
```
