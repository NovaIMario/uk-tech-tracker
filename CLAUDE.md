# Early Careers Tracker: notes for Claude

UK tech internships, placements and graduate jobs, collected from employers' job boards. Live: https://novaimario.github.io/uk-tech-tracker/

## Commands
| Do | Command |
|---|---|
| fetch the jobs | `node scripts/fetch-jobs.mjs` |
| run it locally | `python -m http.server 8000` |

## Where to start reading
- `README.md`, "How it works" and "Adding an employer". `scripts/sources.mjs`: the employers.

## Going live
Push to `main`: GitHub Actions publishes it. Every two hours during the day it also fetches jobs and commits them.

## Watch out
- Plain ES modules with no build step and no dependencies. They don't load from `file://`: use a local server, and
  reload without the cache (Ctrl+Shift+R) after an edit.
- **A bot commits to `main` all day: `git pull` before you start and before you push.**
- Workday boards limit how often we may ask (HTTP 429). The fetcher slows down and marks them as old. Never try to get around the limit.
- job-autofill reads this site's `data/jobs.json`: keep its format.
- Keep the numbers in `README.md` true: measure again when you change what they describe.
- Never commit keys, passwords or `.env` files.
