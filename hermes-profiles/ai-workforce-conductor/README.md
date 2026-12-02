# AI Workforce Conductor Profile Distribution

This distribution installs one **Conductor** Hermes profile for the AI Workforce course. It intentionally does **not** install a complete multi-profile workforce. The learner creates and activates Builder, Reviewer, and Observer Bots progressively in Hermes Desktop.

## Install

`hermes profile install` only works from a local directory containing
`distribution.yaml` at its root, or a git repository whose **root** has one. This
repository hosts several distributions in subfolders, so there is no single-command
"install straight from the repo" option — clone it first, then install from the local
path:

```text
git clone https://github.com/kiaurash/AI-Workforce.git
hermes profile install AI-Workforce/hermes-profiles/ai-workforce-conductor
```

(Replace the path with wherever you cloned the repo.) From a published distribution
repository, use its Git URL with `hermes profile install` instead — but only if
`distribution.yaml` sits at that repository's root; there is no subdirectory syntax,
so a git URL pointed at this repo will not work.

The installer previews the manifest. Credentials, sessions, memories, and runtime logs are not distributed; each learner authenticates locally.

## Post-install activation (do this before any course workflow)

Installing copies `SOUL.md`, `config.yaml`, `templates/`, and `skills/` — it does
**not** select a model/provider. Before using this profile for anything:

1. Run `hermes -p ai-workforce-conductor model` and pick a provider/model.
2. Run one ordinary smoke-test chat (`hermes -p ai-workforce-conductor chat -q "hello"`)
   and confirm it responds normally.
3. Only then run the Conductor's own activation test (see `setup-ai-workforce-roles`
   under Desktop-first setup below) and record a human activation decision.

Treat the profile as **installed, not activated** until step 3 succeeds. Without this
sequence, a later failure in a course workflow is easy to misdiagnose as broken
skills or orchestration when the real cause is an unconfigured model.

## Tool boundary

`config.yaml` restricts this profile to `clarify, file, memory, session_search,
skills, todo` on both the `cli` and `desktop` platform keys — no terminal, code
execution, browser, web, delegation, cron, or kanban. Both keys are set explicitly
because Hermes resolves `platform_toolsets` per-platform: the Desktop app's session
source maps to the `desktop` key internally, not `cli`, so a CLI-only entry would
leave Desktop sessions on that platform's unrestricted default. The `cli` key's
behavior was verified directly in a real chat session; the `desktop` key is
correct per Hermes's own source (`gateway/session_policy.py`'s platform mapping)
but has **not yet been confirmed against a real Hermes Desktop (Electron) launch**.
Run that check once before treating this boundary as Enforced rather than
Governed-by-source-reading: install into a disposable profile, open it in Hermes
Desktop, and confirm terminal/execution/web/delegation/cron/kanban tools are absent
there too.

The Conductor's documented procedure (`skills/run-governed-workforce/SKILL.md`)
never calls any of the excluded tools: it only reads/writes repository artifacts and
sends `message_agent` (a Bot Mode built-in, not gated by this toolset list). This
backs the Conductor's "coordinate, never take the consequential action itself"
authority model with an actual tool boundary rather than relying on `SOUL.md`
instructions alone — the same Enforced/Advisory distinction this course applies
everywhere else.

## Desktop-first setup

1. Open Hermes Desktop and select the installed **AI Workforce Conductor** Bot/profile.
2. Open its canonical Bot Chat.
3. Invoke `/setup-ai-workforce-roles` to create and activate only the roles needed for the learner's current module.
4. Keep the learner's capstone repository open as the project workspace.

## Included skills

- `setup-ai-workforce-roles`: guides Desktop creation and role-activation tests for Builder, Reviewer, and Observer.
- `run-governed-workforce`: coordinates one repository-first Builder → Reviewer run from the Conductor's canonical Bot Chat.

## Evidence rule

Bot messages coordinate asynchronously. Repository artifacts are authoritative. A role is not operational merely because it appears in the Bots tab: it must pass its role-specific activation test and have a recorded human activation decision.
