# hevy-mcp

An MCP server for [Hevy](https://www.hevyapp.com/) running on Cloudflare Workers, built so I can query my training history and log workouts straight from ChatGPT (or Codex, or any MCP client).

Each deployment serves a single Hevy account and holds one live workout session at a time. As you train, you can log sets in conversation, get suggestions for the next set, and review the full workout before anything gets saved. Every write is preview-first - nothing touches your Hevy account until you explicitly approve that exact preview (and stale previews are rejected).

| Mid-workout set logging | Workout summary awaiting approval |
| --- | --- |
| <img src="docs/gym-log-mid-workout.jpg" width="295" alt="Seated leg curl set logged with the next set target and rest time"> | <img src="docs/gym-log-before-save.jpg" width="295" alt="Completed workout summary with the Approve &amp; save workout button"> |

## What it does

- **Live workout sessions:** Start a session from one of your routines ("Start my Pull routine"), log sets as you go with next-set suggestions, and review the finished workout before saving.
- **Read access:** Workouts, routines, exercise history, body measurements, and account info.
- **Progress summaries:** 1 to 12 week training summaries with per-workout rows and weight trends ("How's my volume trending?").
- **Safe edits:** Fix saved workouts, insert missed exercises, update routine targets, or log a body measurement - all previewed and confirmed before writing.
- **Exercise search:** Search Hevy's standard and custom exercise catalog, optionally enriched with your own metadata overlay.
- **Webhooks:** Records the moment a workout is saved, whether from the phone app or from ChatGPT.

It also includes two guided prompts, `start_workout_from_routine` and `analyze_workout_progress`, to drive the session and progress flows end to end.

## Setup

You'll need a Hevy Pro API key, a Cloudflare account, and a ChatGPT plan with custom MCP apps (or another MCP client).

| Guide | What's in it |
| --- | --- |
| [Deploy your own Worker](docs/deployment.md) | Cloudflare setup, secrets, verification |
| [Connect ChatGPT](docs/chatgpt.md) | OAuth, access model, safe first checks |
| [Gym Log coaching guide](docs/gym-log.md) | Live set cards, finish approval, and save verification |
| [Other clients](docs/clients.md) | Codex plugin and more |
| [Development](docs/development.md) | Local dev, repo layout, limits |
| [Exercise catalog](docs/catalog.md) | Optional custom metadata overlay |
| [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) | Data handling · how to contribute |

Once deployed, you can verify it with:

```sh
curl https://YOUR-WORKER.workers.dev/health
# {"status":"ok","name":"hevy-mcp","version":"0.2.0"}
```

## License

Apache-2.0. Copyright 2026 Igal Tabachnik. This project is not affiliated with Hevy; the license covers this code and documentation only.
