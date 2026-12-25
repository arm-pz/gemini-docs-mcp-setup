# gemini-docs-mcp-setup

An agent skill that sets up a coding agent to stop writing outdated Gemini API code. It connects the Gemini Docs MCP server, which gives the agent live Gemini API docs, and installs the official Gemini Agent Skills, which load current SDK patterns when a Gemini task comes up. Then it checks the result with a read-only script and Google's own test prompt. It works through the documented steps for Claude Code, Cursor, OpenAI Codex, VS Code (Copilot) and Antigravity, asks before changing any config, and never prints API keys.

```
npx skills add arm-pz/gemini-docs-mcp-setup
```

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). The checker needs `python3` 3.9+ (standard library only).

Check it loaded: the skill `gemini-docs-mcp-setup` appears in your agent's skill list.

## Ask it things like

- "Set up the Gemini Docs MCP server in Claude Code."
- "Connect Gemini docs MCP and install the Gemini agent skills for Cursor."
- "My coding agent keeps writing Gemini code with google-generativeai."
- "Check whether the Gemini docs MCP is actually connected in this project."

## How it works

1. Runs `scripts/check_gemini_setup.py` to see what is already connected.
2. Picks the route for the agent: the Gemini API plugin on Antigravity, or the agent's documented MCP command or config file plus `npx skills add google-gemini/gemini-skills --skill gemini-api-dev`.
3. Shows the plan and waits for a yes before running or editing anything, merging into existing config.
4. Offers short Gemini API guidelines for `AGENTS.md`, added only after a yes.
5. Reports whether `GEMINI_API_KEY` is set, without showing it.
6. Re-runs the checker, asks for a restart, and gives the agent's status check and the docs' test prompt.

```
python3 scripts/check_gemini_setup.py .
python3 scripts/check_gemini_setup.py . --json
python3 -m unittest discover -s scripts
```

The checker exits 0 when both the Docs MCP server and an official Gemini skill are found, and 1 when either is missing.

## What it does not do

- Write Gemini API application code. Once setup is done, the official `gemini-api-dev` skill guides that.
- Audit or prune a whole agent harness: use `harness-audit`.
- Write general agent rules for a repo: use `portable-harness`.
- Give a Gemini CLI config. Google's coding-agent docs do not list one, so the skill points to Gemini CLI's own MCP docs instead of guessing.
- Change config without approval, or print keys.

## Credit

The idea comes from item 31 of News from Google's "70 of our most helpful tips and prompts of 2026" ([x.com/NewsFromGoogle/status/2135763894199050439](https://x.com/NewsFromGoogle/status/2135763894199050439)) and Trey Nguyen's Google blog post [Improve coding agents' performance with Gemini API Docs MCP and Agent Skills](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-docsmcp-agent-skills/). The setup steps follow the Gemini API docs: [Coding agent setup & developer resources](https://aistudio.google.com/docs/coding-agents), [Setup instructions for coding agents](https://aistudio.google.com/docs/agent-setup-prompt) and [Using Gemini API skills with coding agents](https://aistudio.google.com/learn/gemini-api-skills), plus the [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) README. This skill restates them in its own words and adds the approval step, the read-only checker and the report. The 96.3% pass rate and 63% token figures are Google's April 2026 evaluation results and were not re-run here. Unofficial; not affiliated with Google.

## Nearby names

`chronis10/gemini-docs-mcp` on GitHub is an unrelated FastMCP server for managing Google Docs documents. `philschmid/gemini-api-docs-mcp` is an earlier Gemini API docs MCP server. This repo is neither of those: it is a Skillsmith skill that sets up Google's official Gemini Docs MCP server and Gemini Agent Skills in a coding agent.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | Ground rules, inputs, procedure, output shape and checklist |
| `scripts/check_gemini_setup.py` | Read-only check for the Docs MCP config, official skills, rules and key status |
| `scripts/test_check_gemini_setup.py` | 19 tests: `python3 -m unittest discover -s scripts` |
| `references/setup-by-agent.md` | Documented commands and config for each agent, skill choices, SDK, key check, rules text |
| `references/verify-and-troubleshoot.md` | Checker, restart, status checks, test prompts and fixes |
| `references/source-notes.md` | Where each detail comes from, and the gaps |
| `references/trigger-cases.md` | 14 trigger cases |
| `evals/evals.json` | Eval prompts for the skill itself |

## License

MIT-0. See `LICENSE`.
