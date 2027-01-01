# AI-Directed App & Game Production — Full Reference Playbook

This reference supplements `SKILL.md` with the complete stack audit, beginner game guardrails, slash-command routing, and starter prompts.

## 1. Installed Stack Reference

| Category | Asset | Role |
| :--- | :--- | :--- |
| **Process Backbone** | `superpowers` plugin | `brainstorming`, `writing-plans`, `using-git-worktrees`, `subagent-driven-development`, `test-driven-development`, `requesting-code-review`, `systematic-debugging`, `verification-before-completion`, `finishing-a-development-branch`. |
| **Android Tooling** | `android-cli` plugin (`android-cli`, `compose-preview`, `android-device-hub`) | Official Android docs (`android docs`), templates (`android create`), live Compose `@Preview` side pane (multiple screen sizes/themes), live physical Android test device mirroring (Pixel 8), fast delta deploys (`android run`/`android install`), UI tree (`android layout`), annotated screenshots (`android screen capture`). |
| **Design & Diagrams** | `figma` plugin + MCP, `apple-design`, `generative_ui`, `image-generator` | FigJam diagrams (`figma-generate-diagram`), PRDs (`figma-spec`), Figma libraries/screens/motion/code-connect, clickable in-chat HTML mockups, Nano Banana 2D art/sprites/icons. |
| **Docs & Knowledge** | `context7` MCP, `gemini-api-docs` MCP | Live SDK/framework documentation for Compose, Room, Go, Godot 4.x GDScript, and Gemini API. |
| **Backend & Media** | `auth0`, `n8n-skills`, `gemini-api` (`gemini-api-cli`), `gsheets`, `github` (`gh`) | Auth/SSO, no-code workflows, AI features + generated music/TTS audio, game balancing spreadsheets, repos/PRs/CI/Releases. |

*(Exclude `elias-longform` / `elias-shorts` from production; reserve for post-launch devlogs/marketing.)*

## 2. Slash Command Quick Reference

| Situation | Command |
| :--- | :--- |
| Vague or high-risk idea | `/grill-me` |
| Structured step-by-step plan | `/plan` |
| Hard architecture or stubborn bug | `/boost` |
| Large multi-module build | `/teamwork` |
| Long unattended build until verified | `/goal` |
| Between major stages / long session | `/compact` |
| Persist a correction or platform quirk | `/learn` |
| Live web app / dashboard testing | `/browser` |

## 3. Beginner Game Guardrails (Godot 4.8 → Android)

1. **Start 2D before 3D:** `image-generator` + Godot 4.8 2D is faster, cleaner for AI edits, and runs smoothly at 60 FPS across Android devices.
2. **Text-first Godot assets:** `.gd`, `.tscn`, and `.tres` are plain text—prefer structured scene trees and Signals/EventBus so AI can diff and edit cleanly without GUI clicks.
3. **Progression for first 3 games:**
   - **Game 1 (1 weekend):** One-screen arcade loop (validates full Godot → Android APK export & physical device testing via `android-device-hub`).
   - **Game 2 (1–2 weeks):** Progression + save data + `gsheets` balance sync.
   - **Game 3 (Flagship):** Full dream project built on proven templates.

## 4. Stage Starter Prompts (For User Reference)

- **App Stage 1:** *"I want to build [idea]. Follow our app-game-workflow Stage 1: brainstorm approaches and write a spec before planning."*
- **App Stage 2:** *"Spec approved. Move to Stage 2: FigJam architecture diagram, verify Compose/Room/Go APIs via Context7 + android docs, and write the implementation plan."*
- **App Stage 3:** *"Plan approved. Stage 3 Design — show me interactive mockups using generative UI + apple-design (or build the full Figma file)."*
- **App Stage 4:** *"Design approved. Stage 4 Build in a git worktree using subagent-driven development, TDD, and compose-preview verification."*
- **App Stage 5 / Bugfix:** *"Bug on my Android test device: [symptom]. Capture `adb logcat` and screen/layout via android-cli, run systematic-debugging, add a regression test, fix, and re-deploy."*
- **Game Stage 1:** *"New Godot 4.8 2D Android game: [idea]. Start Stage 1 of app-game-workflow — lock down the 30-second core loop and touch controls first."*

## 5. Existing Project Starter Prompts

- **Discovery:** *"This is an existing project. Follow app-game-workflow Step 0: run Discovery, write docs/current-state.md, and baseline the build and tests. Change nothing yet."*
- **Feature:** *"Add [feature] to this existing app. Keep the current stack and conventions; short spec, plan, characterization tests first, then build."*
- **Bug:** *"Existing app bug: [symptom]. Baseline first, then systematic-debugging with a regression test."*
- **Migration:** *"Migrate [X to Y]. Write a migration plan with rollback and a Room migration tested on a copy of real data."*
