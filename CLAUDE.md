# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

There is no lint script and no test suite/framework configured in this repo. CI (`.github/workflows/ci.yml`) only runs `npm run check` on push/PR — treat that as the minimum bar before committing.

The dev server always runs on port 5000 (hardcoded in `server/index.ts`) and serves both the API and the Vite-built client from one process.

## Gotchas

- **AI Agents are template-based** (`client/src/lib/aiAgents.ts`) — no external API/LLM call. Copy referring to "Taskade AI" (e.g. the DM agent named `'Taskade DM'`, see `WelcomeScreen.tsx`/`StoryDisplay.tsx`) is flavor text only; there is no actual Taskade integration.
- **New Zustand stores** live in `client/src/lib/stores/useYourFeature.tsx`, use the `subscribeWithSelector` middleware, and export a typed hook: `export const useYourFeature = create<YourState>()(subscribeWithSelector(...))`.
- Server-side gotchas (storage layer, sessions) are in `server/CLAUDE.md`.
