# Changelog

## 0.1.0 (2026-12-25)

- Initial release. Sets up a coding agent with the Gemini Docs MCP server and the official Gemini Agent Skills so it writes current Gemini API code, then verifies the setup. Covers Claude Code, Cursor, OpenAI Codex, VS Code (Copilot) and Antigravity with documented commands only. Asks before changing config; never prints API keys.
- Source credit: News from Google, item 31 of "70 of our most helpful tips and prompts of 2026" (https://x.com/NewsFromGoogle/status/2135763894199050439); Trey Nguyen, Google blog post (https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-docsmcp-agent-skills/); Gemini API docs at https://aistudio.google.com/docs/coding-agents. Restated in our own words.
- `scripts/check_gemini_setup.py`: read-only check for the Docs MCP config, official Gemini skills, project rules and key status. Standard library only.
- Tests: 19 script tests pass; 14 trigger cases reviewed by hand, not executed in a live session.
