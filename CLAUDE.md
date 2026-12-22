# FDE portfolio (public repo)

Portfolio projects and a static website with no build step. Everything committed here is public.

## Where things are
| Path | Contents | Read first |
|---|---|---|
| `site/` | The website; project text is written in `site/app.js` | |
| `agentic-delivery-tooling/` | Human-gated backlog agents and skills, standard-library Python | its `README.md` |
| `healthcare-agent-rag/` | Retrieval Q&A over synthetic policies, with an eval | its `README.md` |
| `artha-ai/` | A write-up only; no code | |

## Commands
- Check the site script: `node --check site/app.js`.
- Preview: `cd site && python3 -m http.server 8000` (not run here).
- Agents (dry run): `cd agentic-delivery-tooling/agents && python3 run_weekly_agents.py`. It rewrites `../docs/weekly_review_deck.md` with today's date; don't commit a date-only change.
- Eval: `cd healthcare-agent-rag && pip install -r requirements.txt && python3 eval/run_eval.py` (not run here). It rewrites `eval/eval_results.json`.

## Rules
- Merging a change under `site/` to `main` publishes it to the live site. Open a PR and wait.
- A project's text is in both `site/app.js` and its `README.md`; update them together.
- Data is synthetic. Keep real people's data, internal system names, real metrics and secrets out.
- `artha-ai/`: add nothing about the product beyond what is already published here.
- Never invent facts, figures or results.

## Git
- Run `git fetch` first and branch from `origin/main`. Stage files by name, never `git add -A`.
- Commit, push, open a PR or merge only when asked. Never force-push.

## Keep sessions small
- One project per session. When it is finished, suggest a fresh session.
- Search or read parts of `site/app.js` instead of loading all of it.
