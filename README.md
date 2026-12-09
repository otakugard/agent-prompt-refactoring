# Agent Prompt Refactoring

<img src="assets/icon.webp" alt="Agent Prompt Refactoring" width="112" height="112">

Refactor agent prompts without behavior drift.

A skill by **Otakugard** for agent prompts, system prompts, `AGENTS.md`, shared rule bases, skills, and standard operating procedures.

## Workflow

1. **Read** — inspect governing sources, permissions, dependencies, and the target size.
2. **Classify** — assign each rule KEEP, MERGE, MOVE, or DELETE; record task-required additions separately.
3. **Rewrite** — use concise ASD-STE100 English and preserve owned behavior.
4. **Audit** — compare old and new behavior in both directions.
5. **Verify** — run applicable checks and freeze on PASS.

The complete instructions are in [SKILL.md](skills/agent-prompt-refactoring/SKILL.md).

## Install

For ChatGPT, upload the plugin ZIP using the custom plugin upload flow. For Codex, use a supported plugin marketplace or install the skill directly in a project:

```sh
mkdir -p .agents/skills
cp -R /path/to/agent-prompt-refactoring/skills/agent-prompt-refactoring .agents/skills/
```

For OpenCode, copy the skill directory to `.opencode/skills/` in the project.

## Use

Invoke **Agent Prompt Refactoring** with the target file, scope, and acceptance criteria. For example: `Refactor AGENTS.md without behavior drift. Preserve permissions and verification gates.`

## Package

The root `plugin.json` uses the portable Agent Plugins format. `.codex-plugin/plugin.json` provides the Codex compatibility manifest. Both declare the same identity, publisher, license, and interface. Skill presentation metadata is in `agents/openai.yaml`.

## License

[The Unlicense](LICENSE). SPDX identifier: `Unlicense`.
