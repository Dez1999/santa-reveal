# santa-reveal

This folder is the GitHub Pages site. It must stay in a **separate public repo** from the Secret Santa source code. Do not copy `family.json`, `.env`, or `delivery.csv` here.

## One-time setup

1. Create a public GitHub repository named `santa-reveal`.
2. From this folder:

```bash
git init
git add README.md
git commit -m "Initial reveal site"
git branch -M main
git remote add origin https://github.com/YOURUSER/santa-reveal.git
git push -u origin main
```

3. In the repo on GitHub: **Settings → Pages → Deploy from a branch → main / (root)**.
4. Set `PAGES_BASE_URL` in the Secret Santa `.env` to `https://YOURUSER.github.io/santa-reveal`.

## Available commands (run from project root)

Run these from the main `SecretSanta` folder (not inside `reveal-site/`):

```bash
python3 -m santa check
python3 -m santa test
python3 -m santa draw
python3 -m santa verify
```

- `python3 -m santa check`: validates `family.json` and confirms a valid draw exists.
- `python3 -m santa test`: full rehearsal with dummy picks; writes `delivery-test.csv` and `delivery-test.txt`.
- `python3 -m santa draw`: real draw; writes reveal pages plus `delivery.csv` and `delivery.txt`.
- `python3 -m santa verify`: after gifts are done, prints who got whom (with confirmation phrase).

## Publishing updates

Rerunning a command does **not** update the public GitHub Pages site by itself.

`check`, `test`, and `draw` only change files on your machine (`reveal-site/`, delivery CSVs). The live site updates only after you commit and push from this folder again.

- **`check`** — no pages written; nothing to publish.
- **`test`** — writes dummy pages locally; push if you want those live for a browser rehearsal.
- **`draw`** (including a second draw) — overwrites local pages and bumps the draw number; push again so the public URLs match the new `delivery.csv`. Old published links stay until you push, then they show as superseded.
- **`verify`** — decrypts locally from `delivery.csv` after gifts; it does not touch Pages.

## `santa draw` workflows

### A) Draw with output files only (current behavior)

This is the currently supported flow.

1. Run:

```bash
python3 -m santa draw
```

2. Publish this folder:

```bash
cd reveal-site
git add -A
git commit -m "Draw pages"
git push
```

3. Wait until a personal reveal link loads in a browser.
4. Send emails manually using `delivery.csv` or `delivery.txt`.

### B) Draw with emails automatically sent

Automatic sending is **not available** in the current command set.
The current build is manual-send only (draw output files + your own email).
