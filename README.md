# Blood on the Clocktower — AI Spectator

A full browser simulation of Blood on the Clocktower (Trouble Brewing script) where every player is an AI. Runs as a webapp with Vite.

## Quick Start

```bash
npm install
npm run dev
```

Then open http://localhost:3000 (or the port shown in the terminal).

The landing page links to both the game and the log viewer.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Landing page — links to the game and log viewer |
| `botc-ai.html` | The game — run a full AI-vs-AI simulation |
| `viewer.html` | Log viewer webapp — load exported game logs for replay/analysis |

## Running the Game

### Controls

| Button | What it does |
|--------|-------------|
| ½× 1× 2× 4× | Playback speed |
| ⏸ Pause / ▶ Resume | Pause at any point |
| ↺ New Game | Restart with a fresh random setup |
| 💾 Export Log | Download the current game as a JSON file (for log viewer) |
| ⚙️ Config | Open configuration modal |

### Log Filters

The filter bar above the event log lets you focus on specific event types:

- **All** — everything
- **🌙 Night** — night phase info (what the Storyteller told each player)
- **☀️ Day** — day announcements and public speech
- **💬 Speech** — public dialogue only
- **🗳️ Votes** — nominations and vote tallies
- **🤫 Private** — private sidebar conversations between players
- **💀 Deaths** — kills and executions

## Configuration (⚙️ Config)

### Player Count

5–7 players. Roles scale:

| Players | Townsfolk | Minion | Demon |
|---------|-----------|--------|-------|
| 5 | Washerwoman, Empath, Fortune Teller | Poisoner | Imp |
| 6 | + Monk | Poisoner | Imp |
| 7 | + Slayer | Poisoner | Imp |

### AI Models

Default model: **GPT 5-5**.

Available models: GPT 5-5, Claude Sonnet 4.6, Claude Haiku 4.5, GPT-4o, GPT-4o-mini, or Template (offline, no API).

Set your API endpoint and key in the ⚙️ Config modal, or via environment variables:
- `BOTC_API_BASE` — OpenAI-compatible API base URL (e.g. `https://api.openai.com/v1`)
- `BOTC_API_KEY` — API key

When an LLM is selected, the game plays at full speed using template text first. LLM-generated lines arrive asynchronously and replace in-place (brief gold highlight). Falls back to templates silently on any API error.

## Reviewing a Game Log

1. In the main game, click **💾 Export Log** — downloads a `botc-YYYY-MM-DD-....json` file
2. Navigate to the **Log Viewer** (from the landing page or game nav)
3. Drag & drop the JSON file onto the page (or click to browse)

The log viewer shows:
- **Player panel** — all roles revealed, claims, alive/dead status, suspicion bars
- **Event log** — full filterable timeline with the same filters as the main game
- **Search** — full-text search across all log entries
- **Day/Night navigation** — jump to any phase via the sidebar
- **Game stats** — vote counts, who was on which team, Fortune Teller red herring, model used

## Game Rules Implemented

Script: **Trouble Brewing**

| Role | Team | Ability |
|------|------|---------|
| Washerwoman | Townsfolk | Night 1: learn 2 players, 1 is a named Townsfolk role |
| Empath | Townsfolk | Each night: count of evil living neighbours |
| Fortune Teller | Townsfolk | Each night: pick 2 players — is one the Demon? (red herring possible) |
| Monk | Townsfolk | Each night: protect 1 player from Demon kill |
| Slayer | Townsfolk | Once per game: publicly shoot 1 player, kills if they're the Demon |
| Poisoner | Minion | Each night: poison 1 player (their ability misfires next night+day) |
| Imp | Demon | Each night (not first): kill 1 player |

**Win conditions:**
- Good wins when the Imp is executed during the day
- Evil wins when only 2 players remain alive at dawn

**Implemented mechanics:** poison misfires, Monk protection redirect, FT red herring, evil team bluff roles, suspicion propagation, structured nomination/voting (>50% to execute, one execution per day, each player nominates once).
