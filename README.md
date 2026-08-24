# Focus Flow

A minimal Pomodoro-style focus timer that runs entirely in the browser — no build step, no dependencies.

## Features

- **Focus / Short break / Long break** modes (25 / 5 / 15 minutes)
- **Task list** — add tasks, select one as active, mark done, delete
- **Pomodoro count per task** (🍅 tally) that increments each completed focus session
- **Daily streak tracking** with a 🔥 counter
- **State persisted** to `localStorage`, so tasks and streaks survive a page reload
- Audible chime on session completion

## Usage

Open `index.html` in any modern browser — that's it.

```bash
# or serve it locally
python -m http.server
```

Then visit `http://localhost:8000`.
