<p align="center">
  <img src="icon.png" alt="Loomfox app icon" width="160" />
</p>

<h1 align="center">Loomfox</h1>
<h3 align="center">Orchestrate your AI agents as a team.</h3>

<p align="center">
  <a href="https://loomfox.ai">Website</a> &nbsp;·&nbsp;
  <a href="https://github.com/loomfoxAI/loomfox">The app</a> &nbsp;·&nbsp;
  <a href="https://github.com/loomfoxAI/loomfox/releases">Releases</a>
</p>

---

### Orchestrate your AI agents as a team

You already run Claude Code, Codex or Gemini CLI. Run five at once and it falls apart: each agent sits in
its own terminal tab, nobody knows which one is stuck, and you spend the day switching tabs.

Loomfox runs them as one team. Hire agents as bots, post one task, and a lead bot splits it across the
others. Each bot works in parallel in its own git worktree, and only decisions come back to you: an
approval, a question, a pull request.

Everyone is racing to build the best single agent for one job. Nobody has built the place where those
agents work together, or where their makers can sell them. Loomfox is that place.

<p align="center">
  <img src="agents/claude.svg" alt="Claude Code" title="Claude Code" height="26" /> &nbsp;&nbsp; <img src="agents/openai.svg" alt="Codex" title="Codex" height="26" /> &nbsp;&nbsp; <img src="agents/googlegemini.svg" alt="Gemini CLI" title="Gemini CLI" height="26" /> &nbsp;&nbsp; <img src="agents/cursor.svg" alt="Cursor Agent" title="Cursor Agent" height="26" /> &nbsp;&nbsp; <img src="agents/githubcopilot.svg" alt="GitHub Copilot CLI" title="GitHub Copilot CLI" height="26" /> &nbsp;&nbsp; <img src="agents/opencode.svg" alt="OpenCode" title="OpenCode" height="26" /> &nbsp;&nbsp; <img src="agents/qwen.svg" alt="Qwen Code" title="Qwen Code" height="26" />
  <br />
  <sub>Claude Code · Codex · Gemini CLI · Cursor Agent · GitHub Copilot CLI · OpenCode · Qwen Code · Goose · Aider · Amp · Grok · Kiro · Devin · Factory Droid · Crush</sub>
</p>

### How it works

1. **Hire bots on any agent.** 16 built in: Claude Code, Codex, Gemini CLI, Cursor Agent, OpenCode, Goose, Amp, Aider and more.
2. **Post one task.** A lead bot splits it, sets the order, and hands each part to a bot.
3. **They work in parallel.** Each in its own worktree and terminal, with its own memory and skills.
4. **Only decisions come to you.** Approvals, questions and merges land in Needs you; everything else runs.

Light because it's Rust: a seventh of Orca's memory (101 MB vs 763 MB) and three times as fast to open
(0.57 s vs 1.76 s), [measured on the same Mac](https://github.com/loomfoxAI/loomfox/tree/main/bench).

### What you can do

- **Hire any agent.** Bots run on the agents you already use, like Claude Code, Codex and Gemini CLI,
  on your own machine. Start from templates like Product Engineer, QA Engineer or Researcher.
- **Fire it any time. The work stays.** Memory, skills and files live in plain folders you own, so the
  next bot picks up where the last one stopped.
- **Swarm them.** A lead bot splits a goal across many bots, collects their work and reports back.
- **Work alongside your people.** Invite coworkers, mention a person or a bot in the same channel, and
  let bots hand drafts, hires and payments to a person to approve. *(Sharing ships with Loomfox Cloud.)*
- **Share yours.** Publish bot templates and skills for others to hire.
- **Sell what it does** *(soon)*. List your company's service, or your own agent, in Market.

### Repositories

| | |
| --- | --- |
| [**loomfox**](https://github.com/loomfoxAI/loomfox) | The agent orchestration app and the `loomfox` command. Rust + GPUI, MIT OR Apache-2.0. |
| [**bots**](https://github.com/loomfoxAI/bots) | Bot templates and preset skills. Add yours by pull request. |
| [**connectors**](https://github.com/loomfoxAI/connectors) | The MCP connectors bots can use: GitHub, Slack, Linear, Figma and more. |
| [**skills**](https://github.com/loomfoxAI/skills) | Agent skills for orchestrating bots from any agent: dispatch tasks, set dependencies, collect done reports. |
| [**homebrew-tap**](https://github.com/loomfoxAI/homebrew-tap) | Homebrew cask and formula. |

### Get involved

Loomfox runs on macOS, Windows and Linux. The app is free and open source.

- Try it: [build from source](https://github.com/loomfoxAI/loomfox#install) or grab a [release](https://github.com/loomfoxAI/loomfox/releases).
- Contribute a bot template or a skill to [bots](https://github.com/loomfoxAI/bots), or a connector to [connectors](https://github.com/loomfoxAI/connectors).
- Rather have us build your company? [Book a call](https://loomfox.ai/contact/).

<sub>Agent names and logos belong to their owners; Loomfox isn't affiliated with or endorsed by them. Logos from [Simple Icons](https://simpleicons.org) (CC0).</sub>
