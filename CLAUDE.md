# DiscordBot

## Overview
Single-file Discord music bot (`bot.py`) using discord.py slash commands, yt-dlp for YouTube extraction and ffmpeg for streaming.

## Commands
- Dev: `python bot.py` (needs `.env` with `DISCORD_TOKEN`)
- Install: `pip install -r requirements.txt` (inside `.venv`)
- Lint/test: none configured yet; CI byte-compiles `bot.py`

## Architecture
Per-guild `GuildPlayer` (queue + current track) held by `MusicBot`. `/play` resolves title/URL in a thread and queues it; `play_next` pipes `yt-dlp -o -` into ffmpeg (googlevideo returns 403 to ffmpeg's own HTTP client) and chains playback via the `after` callback.

## Gotchas
- yt-dlp breaks often when YouTube changes; fix with `pip install -U yt-dlp`.
- Set `DISCORD_GUILD_ID` for instant slash-command sync during development.
- `davey` is pinned `<0.2`: with 0.2.0 the bot joins voice and "plays" but nobody hears it (DAVE session never ready). Check `vc._connection.can_encrypt` when audio is silent.

## Git workflow

```
feat/* ─┐
fix/*  ─┴─► development ──(release PR)──► main
                            hotfix/* ───► main
```

- `main` holds released code; `development` is the integration branch and the default branch.
  Both are protected: no deletion, no force push, no direct commits. Changes land only through
  PRs with green CI.
- New work: branch from `development` as `feat/<topic>` or `fix/<topic>` and open the PR against
  `development`. This also applies to Claude Code worktrees and cloud sessions: never use
  `claude/*` or other prefixes, and never target `main` from a feature branch.
- Urgent production fix: branch from `main` as `hotfix/<topic>` and open the PR against `main`.
  CI merges `main` back into `development` afterwards.
- Release: PR from `development` to `main`, merged with a merge commit (no squash or rebase).
- Head branches are deleted automatically after the merge.
- CI (`.github/workflows/ci.yml`, job `ci`) runs lint, tests and build on every push to every
  branch and on every PR. It must pass before merging.
- Versioning is automatic (`.github/workflows/version.yml`), `X.Y.Z` starting at `1.0.0`:
  a merge into `development` bumps Z; `development` → `main` bumps Y and resets Z; `hotfix/*` →
  `main` bumps Z. Every bump on `main` is tagged `vX.Y.Z`. X is only bumped by hand, in a PR that
  edits the files listed in `.github/version-files`. Never change the version otherwise, and leave
  `version-bot` commits alone.
