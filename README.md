<h1 align="center">game-agents</h1>

<p align="center">Seven Claude Code agents that split game work the way a studio does.</p>

---

One agent doing everything grades its own homework. Here each agent has one job and its own folders, and the two that judge the work cannot edit it.

| Agent | Ask it for |
|---|---|
| `level-designer` | A playable greybox and a plan with real measurements |
| `environment-artist` | Walls, ground, plants, props and materials |
| `technical-artist` | Shaders, lighting, flicker and frame time |
| `gameplay-programmer` | Physics, controls, camera and scoring |
| `character-animator` | Poses, weight, falls and cloth |
| `qa-playtester` | A bug list with steps to repeat each one. Never fixes |
| `art-director` | What looks fake and why, worst first. Never edits |

## Quick start

1. Get the files:

   ```bash
   git clone https://github.com/zainzafar90/game-agents.git
   ```

2. Copy them into your game. `-n` keeps any file you already have:

   ```bash
   mkdir -p your-game/.claude/agents
   cp -n game-agents/agents/*.md your-game/.claude/agents/
   cp -n game-agents/GAME.md your-game/
   ```

3. Fill in the `<...>` parts of `GAME.md`: folders, commands, look and limits. The agents depend on it.
4. Start Claude Code in your game's folder and name an agent.

## Build a new stretch

Go in this order. Each step has to pass before the next one starts.

1. "Use the **level-designer** to plan and greybox the bridge."
2. "Use the **environment-artist** to block out the bridge, big shapes only."
3. "Use the **environment-artist** to finish the first zone, then the **technical-artist** to light it."
4. "Use the **qa-playtester** on the bridge."
5. "Use a fresh **art-director** to compare these frames with the reference photos."
6. Fix the worst findings and repeat steps 4 and 5.

The art-director works best with real photos to compare against, and with someone who has not watched the work being made. Start a new one each time.

## Change or add an agent

Each agent is one Markdown file in `.claude/agents/`. Copy one, then change its name, its description, what it owns and how it proves its work. The `model` line picks the Claude model: the art-director uses `opus`, the rest use `sonnet`.

> **Note:** Several agents running together use tokens quickly. Try one zone first.

## License

[MIT](LICENSE)
