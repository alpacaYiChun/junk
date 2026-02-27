---
description: Workspace development rules for the Soc Ops project.
---

# Soc Ops Workspace Instructions

## Mandatory Development Checklist
- [ ] Lint: npm run lint
- [ ] Build: npm run build
- [ ] Test: npm run test

## Project Basics
- Stack: React 19, TypeScript, Vite, Tailwind CSS v4.
- Runtime: Node.js 22+.
- Goal: keep changes minimal and task-scoped.

## Commands
- Install: npm install
- Dev: npm run dev
- Lint/Build/Test: run all three before handoff.

## Code Organization
- src/components: UI and screens.
- src/hooks: game state orchestration.
- src/utils: pure logic helpers.
- src/data and src/types: content and shared types.

## Development Rules
- Prefer root-cause fixes.
- Match existing TypeScript and React style.
- Avoid new dependencies unless required.
- Do not change unrelated behavior.

## Tailwind v4
- Use @import "tailwindcss".
- Keep tokens in @theme.
- Use @theme inline only for runtime CSS variables.
- Avoid legacy v3 config patterns.

## Python + MCP (Optional)
- Python interpreter: C:/Program Files/Python311/python.exe.
- Python dev tools: requirements-dev.txt.
- MCP server config: .vscode/mcp.json.
