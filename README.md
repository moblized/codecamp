# Prompt to Prod

A single-file browser game that teaches you to vibe code well: steer an AI pair programmer to ship a real app without merging slop.

You play five sprints building **Streakly**, a small habit tracker, inside a dark IDE with three panes:

- **AI chat and prompt builder** on the left
- **Code and diff viewer** in the middle
- **Live app preview and telemetry** on the right

On phones the panes become tabs, with the meters pinned at the top.

## How to play

Open `index.html` in any modern browser. There is nothing to install, no build step and no API key.

Three meters run the game:

| Meter | What it tracks |
| --- | --- |
| Ship readiness | Working features. Launch needs 100%. |
| Code health | Drops with sloppy merges, hidden bugs and needless rewrites. At 0% you hit a **Spaghetti Meltdown**. |
| Context clarity | How much of the thread the AI still remembers. **Fresh thread + summary** restores it for 1 turn, and the quality of your handoff spec decides how much. |

You get 20 turns. After that, each extra turn costs 3% ship readiness.

## The five sprints

1. **The Blank Canvas** (scoping and constraints). Build the first prompt from blocks. Goal, stack, edge cases, output format and an out-of-scope list give you a clean MVP. "Make it awesome" or "build everything at once" gives you a bloated mess in the preview.
2. **The Diff Trap** (spotting hallucinations). Tap the bad lines in an AI diff before merging: an invented date-fns function, a hardcoded API key and a silently deleted `saveHabits()` call. Real-but-unfamiliar APIs are decoys, and rejecting them costs you.
3. **The Crash Loop** (debugging with signal). Choose up to four pieces of evidence for the AI. A stack trace plus the saved data finds the root cause in one shot. Vague input, untested theories or the whole `src/` folder make it loop and rewrite files that weren't broken.
4. **Context Rot** (knowing when to reset). Context drops to 18% after a 212-message session. Spot the symptoms in the AI's reply, then reset with a handoff spec that fits a 400-token budget. Arguing or shouting in the old thread only makes things worse.
5. **Ship or Refactor** (tight iteration). Scope one feature, accept, reject or request fixes on each hunk, turn down "helpful" offers (but take the useful test), then clear the release gate one small task at a time.

Every move ends with a **Vibe check** that explains why it worked or didn't. The end screen gives you a **Vibe Coder Rank** (Copy-Paste Gambler, Prompt Tinkerer, Context Architect or Staff Vibe Engineer) and a cheat sheet you can copy or download as Markdown.

## Tech

- One HTML file with inline CSS and JavaScript and no dependencies. It uses Geist from Google Fonts when available and falls back to system fonts.
- Sound effects are synthesized with the Web Audio API, with a mute toggle that remembers your choice.
- The code snippets shown in the game live in `<script type="text/plain">` templates inside the HTML, so you can edit them without escaping anything.
- Works from about 360px wide up to large desktop screens, and respects `prefers-reduced-motion`.
