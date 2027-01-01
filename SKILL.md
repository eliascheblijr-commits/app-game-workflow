---
name: app-game-workflow
description: Use when starting, scoping, architecting, designing, building, or testing a new app, Android app, Go backend, or Godot game from idea to release, or when the user asks to follow their AI-directed production workflow.
---

# AI-Directed App & Game Production Workflow

## Operating Model

The user acts as **Product Director & QA Tester** (owns what/why, gate approvals, and physical Android device testing on their Pixel 8). The agent executes all specs, diagrams, designs, code, tests, builds, and deployments. **Never skip a gate or start implementing before the preceding gate is approved.**

---

## App Production Pipeline (5 Ordered Stages)

Follow these stages in strict order for **general Android apps** (Kotlin/Compose + Room WAL, responsive across Android screen sizes/densities; tested locally on the user's physical Pixel 8) and Go `linux/arm64` backends on Oracle VM behind Caddy:

| Stage | Required Skills / MCPs / Tools | Exit Gate (User Approval) |
| :--- | :--- | :--- |
| **1. Idea & Spec** | **REQUIRED:** `superpowers:brainstorming` (suggest `/grill-me` first if vague). Optional: `research` subagent, `figma-spec`. | User approves written spec (`docs/superpowers/specs/`). |
| **2. Architecture** | **REQUIRED:** `superpowers:writing-plans` (or `/plan`). Verify current APIs via `context7` MCP and `android-cli` (`android docs`). Visualize system/ERD/flows via `figma-generate-diagram`. Optional: `auth0`, `gemini-api`, `n8n-skills`. Suggest `/boost` for hard tradeoffs. | User approves architecture diagram + ordered task plan. (Suggest `/compact`.) |
| **3. Design** | **Light Track (MVPs):** `generative_ui` interactive mockups + `apple-design` + `image-generator`. **Full Track (Flagship):** `figma-create-new-file` → `figma-generate-library` → `figma-generate-design` + `apple-design` / `figma-use-motion`. | User approves screens, visual direction, and motion feel. |
| **4. Build** | **REQUIRED:** `superpowers:using-git-worktrees`, `superpowers:subagent-driven-development` (or `/teamwork` / `/goal`), `superpowers:test-driven-development`, `superpowers:requesting-code-review`. Pull UI via `figma-design-to-code` + `figma-implement-motion`. Scaffold/deploy Android via `android-cli` (`android create`, `android run`); verify Compose UI across device sizes/themes in `compose-preview` side pane after edits. Verify live APIs with `context7` MCP. | All planned tasks built, reviewed, and Compose previews verified. |
| **5. Test & Ship** | **REQUIRED:** `superpowers:verification-before-completion` (real build/test logs before claiming done). Mirror & inspect on the connected Android test device (Pixel 8) via `android-device-hub`, `android layout`, `android screen capture`, `adb logcat`, and `sqlite3`. Test web UIs via `browser` subagent. **On ANY bug:** `superpowers:systematic-debugging`. Ship via `superpowers:finishing-a-development-branch` + `github` (`gh`). | User verifies on physical Android device; PR merged / released via `gh`. |

---

## Game Production Pipeline (Godot 4.8 → Android APK)

Games target **general Android devices** (responsive viewports, touch ergonomics, Mobile/Compatibility renderer) and are playtested locally on the user's physical Pixel 8. Because games cannot be proven on paper, insert a **Graybox** and **Vertical Slice** loop before scaling art or levels:

| Stage | Required Skills / MCPs / Tools | Exit Gate |
| :--- | :--- | :--- |
| **1. Core Loop** | `superpowers:brainstorming` (+ `/grill-me`). Define the 30-second core loop, Android touch controls, and strict scope cap (start 2D). | User approves 1-page GDD. |
| **2. Architecture** | `superpowers:writing-plans`, `figma-generate-diagram` (game & player state machines), `context7` MCP (Godot 4.x GDScript docs), `gsheets` (balancing tables). | User approves architecture & scene/signal map. |
| **3. Graybox ("Find the Fun")** | `superpowers:using-git-worktrees`, `superpowers:executing-plans`. **Colored shapes ONLY—zero art, menus, or audio.** Export Android APK (Mobile/Compatibility renderer) and deploy to physical test device via `android install` / `android-device-hub`. | **Fun Gate:** Core touch loop feels fun on device. |
| **4. Vertical Slice** | `image-generator` (2D sprites/tilesets), `figma-generate-design` + `apple-design` (touch HUD), `gemini-api-cli` (music/TTS/SFX). Polish **1 complete minute/level** end-to-end. | **Style Gate:** Slice looks and feels locked on device. |
| **5. Content Scale-Up** | `superpowers:subagent-driven-development` (or `/teamwork`), `gsheets` → JSON/CSV/`.tres` balance sync, `superpowers:test-driven-development` (GDScript unit tests for math/saves). | All planned content integrated & tested. |
| **6. Juice & Feel** | Screen shake, hit-stop, particles, audio pitch variation, Android haptics (`Input.vibrate_handheld()`), shaders, springy HUD transitions (`apple-design`). | Feel pass approved on device. |
| **7. Playtest & Release** | `superpowers:verification-before-completion`, `android-device-hub` + `android screen capture` + `adb logcat`, 60 FPS / thermal / aspect-ratio & safe-area / Android lifecycle checks, `superpowers:systematic-debugging` on any defect, `github` (`gh release create`). | Verified 60 FPS Android APK tagged and released. |

---

## Discipline & References

- **Never guess-fix bugs:** Always invoke `superpowers:systematic-debugging` + `adb logcat` / real reproduction.
- **Context hygiene:** Recommend `/compact` at major stage transitions and `/learn` whenever a durable preference or platform quirk is discovered.
- **Full reference:** See [references/full-playbook.md](./references/full-playbook.md) for the complete tool audit, flowcharts, beginner game guardrails, and user prompt templates.
