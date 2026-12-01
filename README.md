# devdeck

A dev cockpit for Claude Code, Codex and git worktrees, on your Mac and your phone.

When you run several coding agents at once, each in its own worktree, it gets hard to keep track of them: which one is still working, which one is waiting for you, what each has changed, and whether its PR is green. devdeck puts all of that on one page. It runs on your Mac, keeps every terminal alive in tmux, and serves a dashboard you can open in the Mac app, a browser, or on your phone.

## What you get

- **Sessions**: a terminal in any folder or worktree, grouped into folders. The same session is reachable from the Mac and the phone, and keeps running when you close the window.
- **Agent status**: a dot on each session shows whether Claude or Codex is working, idle, or needs you. Answer its prompts in one tap.
- **Worktrees**: create one from `main` or from another worktree (with its changes), and see its code and dev servers alongside.
- **Changes and Code**: the diff for each session's folder, and an editor (code-server) right next to the terminal.
- **Pull requests**: status, checks and conflicts for each worktree, using your `gh` login.
- **Artifacts**: the claude.ai pages and docs Claude made in a session.
- **Claude usage**: your 5-hour and weekly limits, live.
- **Schedules**: run a command at a set time, on a cron expression, or when a Claude limit resets, with a log of each run.
- **Phone**: a full terminal with a compose box, over Tailscale. Installs as an app from the browser.
- **Mac app**: a window onto devdeck, with updates in its menu.

## Requirements

- A Mac with Apple Silicon
- [Homebrew](https://brew.sh) (the installer uses it to install devdeck, Node and tmux)
- Optional: [GitHub CLI](https://cli.github.com) (`gh`), signed in, for pull request status
- Optional: [Tailscale](https://tailscale.com) on the Mac and the phone, for phone access

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/kavinvenkatachalam/devdeck/main/install.sh | sh
```

That's it: this installs devdeck, starts it, and opens the devdeck app. Everything else happens in the app.

## Getting started

1. In the app, create a session: pick a folder, or create a new worktree from a repo.
2. Run `claude` or `codex` in the session's terminal. Its status dot shows up in the sidebar.
3. For your phone, open **Settings → Phone access** and follow the steps.

Updates show up as *Update* in the sidebar and *Restart to Update* in the app menu. Your terminals keep running through updates and restarts.

### Optional

- **Start at login**: run `devdeck autostart on` once.
- **Exact status dots**: devdeck reads Claude's status off the screen. For exact dots, run `devdeck hooks`, merge what it prints into `~/.claude/settings.json`, and restart Claude.

## Uninstall

```bash
devdeck autostart off; devdeck stop; devdeck desktop uninstall; brew uninstall devdeck
```

## Where things live

| What | Where |
|---|---|
| Settings | `~/.config/devdeck` |
| State and logs | `~/.local/state/devdeck` |
| Dashboard | `http://localhost:4317` (set `PORT` to change it) |

## Develop

devdeck runs its TypeScript source directly with Node 22.6+, so there is no build step.

```bash
npm install
ln -s "$PWD/bin/devdeck" ~/.local/bin/devdeck   # puts `devdeck` on your PATH
devdeck                                         # http://localhost:4317
npm run check && npm test                       # type-check and tests
```

`devdeck help` lists the other commands (stop, restart, logs, and so on). To try a checkout next to your running devdeck, start it on another port: `PORT=4318 devdeck run`.

| Folder | What's in it |
|---|---|
| `src/` | The server: sessions (tmux), worktrees, diffs, PRs, schedules, Claude usage |
| `public/` | The dashboard (web app and phone PWA) |
| `bin/` | The `devdeck` command and the Claude Code hook |
| `desktop/` | The Mac app (`npm install && npm start` there) |
| `test/` | Tests |

To release, push a version tag: `git tag v0.5.1 && git push origin v0.5.1`. GitHub Actions builds devdeck and the app, publishes the release, and updates the Homebrew formula.

## License

MIT
