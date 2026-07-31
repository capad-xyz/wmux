# wmux Runbook

wmux is a Windows-only terminal multiplexer for AI coding agents: an Electron app with
workspaces, split panes, and draggable surfaces (terminal / browser / markdown / diff),
plus a named-pipe API and a `wmux` CLI so agents can drive the UI. This runbook is the
operational layer for one person rebuilding, testing, and shipping it from a cold start.
It does not repeat `README.md` (features, keyboard shortcuts, full CLI reference),
`CLAUDE.md` (architecture, per-file roles, the manual ASAR release path), `CONTEXT.md`
(glossary), or `docs/config.md` (`~/.wmux/config.toml` format) - read those for
*what things are*; read this for *how to get it running and out the door*.
Current state: version 0.39.1, checked out on branch `fix/diff-pane-nongit-freeze`,
`npm test` green (55 files / 572 tests, ~22s, verified).

## Stack

- Node.js: CI pins **20** (`.github/workflows/release.yml`, `node-version: 20`). No
  `.nvmrc`, no `engines` field in `package.json`. Verified working locally on **v24.16.0**
  with npm **11.13.0**.
- Package manager: **npm**, `package-lock.json` present (`lockfileVersion: 3`). No yarn/pnpm.
- Electron **43.0.0** (devDependency); packaged with **electron-builder 26.15.3**.
- TypeScript **6.0.3**, two projects: `tsconfig.json` (renderer, `noEmit`) and
  `tsconfig.node.json` (main/preload/shared/cli, emits to `dist/`).
- Renderer: **React 19.2.7** + **Zustand 5.0.14**, bundled by **Vite 8.1.0**
  (`vite.config.ts`, root `src/renderer`, out `dist/renderer`).
- Terminal: **@xterm/xterm 6.0.0** + WebGL/fit/search/image/unicode11/progress addons,
  PTY via **node-pty 1.1.0** (prebuilt binaries, no gyp build - `electron-builder.json`
  sets `"npmRebuild": false`).
- Tests: **Vitest 4.1.9**, `environment: 'node'`, `tests/**/*.test.ts` (`vitest.config.ts`).
- Lint: **ESLint 10.6.0** (`eslint.config.mjs`).
- Database: none. No server, no ORM, no migrations.
- Website: static HTML in `site/`, deployed to Netlify (`netlify.toml`, `publish = "site/"`).

## Prerequisites

Windows 10/11 x64. This project is Windows-only by design (ConPTY, `\\.\pipe\` named
pipes, HKCU registry writes) - it will not build or run meaningfully on Linux/macOS,
and it does **not** need WSL, Docker, Android SDK, or a Rust toolchain.

Required:

- **Node.js 20.x LTS or newer** (24.x verified). Install with winget:

```powershell
winget install OpenJS.NodeJS.LTS
```

- **Git for Windows** (2.47.1 verified). Needed at runtime too: `src/main/diff-provider.ts`
  shells out to `git` for diff panes.

```powershell
winget install Git.Git
```

Optional / fallback only:

- **Visual Studio Build Tools (C++ workload) + Python with `setuptools`** - only needed if
  node-pty's prebuilt binaries fail and it falls back to `node-gyp rebuild`. CI carries a
  `pip install setuptools` step for exactly this (`.github/workflows/release.yml`). On a
  normal install the prebuilds are used and no compiler is required.
- **GitHub CLI (`gh`)** if you publish releases by hand rather than by tag push.

## First-time setup

1. Clone.

```bash
git clone https://github.com/capad-xyz/wmux.git
```

2. Enter the repo.

```bash
cd wmux
```

3. Install dependencies. Use `npm ci` (honours the lockfile exactly).

```bash
npm ci
```

**Do not add `--ignore-scripts`** - see "Common startup failures" #1 for what it actually
costs here (less than folklore says, but still a ~235 MB surprise at first launch).
Success signal: `npm ci` completes, and after the first Electron launch
`node_modules/electron/dist/electron.exe` exists (~235 MB) with
`node_modules/electron/path.txt` containing `electron.exe`.

4. Compile the main process, preload, and CLI. Electron's entry point
   (`package.json` -> `"main": "dist/main/index.js"`) does not exist until this runs.

```bash
npm run build:main
```

Success signal: `dist/main/index.js`, `dist/preload/`, `dist/cli/wmux.js`,
`dist/cli/wmux-hook.js` all exist.

5. Build the renderer once. `npm run dev` serves the renderer from Vite and does not
   need this, but any non-dev run (`electron .` after packaging, or a packaged build)
   loads `dist/renderer/index.html` from disk.

```bash
npx vite build
```

Success signal: `dist/renderer/index.html` plus `dist/renderer/assets/index-*.js`.

6. Verify the checkout.

```bash
npm test
```

Success signal: `Test Files 55 passed (55)` / `Tests 572 passed (572)` in roughly 20-40s.
Two suites touch the real system - `pty-manager.test.ts` spawns real `cmd.exe` PTYs and
`renderer-typecheck.test.ts` shells out to the real `tsc` - so a first run can be slow.

7. Start the app in dev mode.

```bash
npm run dev
```

Success signal: Vite prints `Local: http://localhost:5199/`, then an Electron window
opens. If Vite reports any port other than 5199, stop and read failure #3.

There is **no `.env` file and no `.env.example`** in this repo, and nothing to seed.
Runtime configuration lives in `~/.wmux/config.toml` (optional - see `docs/config.md`)
and in the environment variables below.

## Environment variables

None of these are required to build or run from source. `.gitignore` lists `.env` but no
such file exists or is read by the code.

| Name | Required? | What it is | Where to get it | Example |
|---|---|---|---|---|
| `WMUX_INSTANCE` | No | Runs a second, isolated wmux side-by-side: suffixes both the named pipe (`\\.\pipe\wmux-<name>`) and the APPDATA dir (`%APPDATA%\wmux-<name>`). See `src/shared/instance.ts`. | You choose it | `dev` |
| `VITE_DEV_PORT` | No | Port the main process loads in dev. Read at `src/main/window-manager.ts` (`process.env.VITE_DEV_PORT \|\| '5199'`). Must match the port Vite actually bound. | You choose it | `5200` |
| `WMUX_DISABLE_UPDATER` | No | `1` turns the auto-updater off entirely (`src/main/updater.ts`). Set this on a dev machine you do not want silently updated. | You choose it | `1` |
| `WMUX_MIN_RELEASE_AGE_DAYS` | No | Quarantine window before a downloaded update may install (default 3). `src/main/updater.ts`. | You choose it | `7` |
| `WMUX_REMOTE` | No | `host:port` of a remote wmux `bridge` to drive over an SSH tunnel. | The remote machine | `127.0.0.1:9787` |
| `WMUX_REMOTE_TOKEN` | No, secret | Auth token for that remote bridge. **Secret - never commit.** | `wmux token` on the remote | `<redacted>` |
| `WMUX_PIPE_TOKEN` | No, secret | Auth token for privileged V2 pipe calls. Auto-generated at startup, persisted 0600 at `%APPDATA%\wmux\pipe-token`, and injected into shells wmux spawns. **Secret.** | Generated; read from that file | `<redacted>` |
| `WMUX_PIPE` | Injected | Named pipe path. wmux sets it in every shell it spawns; the CLI honours it. | Set by wmux | `\\.\pipe\wmux` |
| `WMUX_SURFACE_ID` | Injected | ID of the surface a shell is running in; most `wmux` CLI commands default their `--surface` to it. | Set by wmux | `surf-<uuid>` |
| `WMUX_CLI` | Injected | Path to `wmux.js` used by the `cli-bin` shim. | Set by wmux | `<resources>\cli\wmux.js` |
| `WMUX` | Injected | Always `1` inside a wmux shell. Use it to detect wmux from scripts. | Set by wmux | `1` |

CI-only secrets, configured as GitHub repository secrets on the publishing repo - never in
the working tree:

| Name | What it is |
|---|---|
| `SIGNPATH_API_TOKEN` | SignPath Authenticode signing token. Signing steps are skipped when unset. `<redacted>` |
| `SIGNPATH_ORGANIZATION_ID` | SignPath org id, same gate. `<redacted>` |
| `WINGET_TOKEN` | Classic PAT with `public_repo` scope for the winget-pkgs PR bot. `<redacted>` |

## Running it

| Mode | Command | Notes |
|---|---|---|
| Dev (hot reload) | `npm run dev` | `concurrently` runs `vite --port 5199` and, once `wait-on` sees it, `electron .`. Renderer hot-reloads; **main/preload/CLI do not** - rerun `npm run build:main` and restart Electron after editing `src/main`, `src/preload`, `src/cli`, or `src/shared`. |
| Main/preload/CLI build | `npm run build:main` | `tsc -p tsconfig.node.json` -> `dist/`. Fast, seconds. |
| Renderer build | `npm run build:renderer` (or `npx vite build`) | -> `dist/renderer/`. |
| Full package | `npm run build` | `tsc` + `vite build` + `electron-builder` -> `release/wmux-<version>-setup.exe`. Slow, downloads electron-builder toolchain on first run. |
| Tests | `npm test` | Vitest, single run, 55 files / 572 tests. |
| Tests (watch) | `npm run test:watch` | |
| Single test file | `npx vitest run tests/unit/diff-provider.test.ts` | |
| Typecheck | `npm run typecheck` | Both tsconfigs. Also enforced from inside the suite by `tests/unit/renderer-typecheck.test.ts`. |
| Lint | `npm run lint` | ESLint over `src/`. **Known-red** - see Gotchas. Not wired into CI. |
| Icons | `npm run build:icons` | Rasterizes via Electron (not sharp/resvg). |
| Site preview | any static server over `site/` | Static HTML; no build step (`netlify.toml` command is an `echo`). |

Ports in play:

- **5199** - Vite dev server (`vite.config.ts`, `strictPort: false` - it will silently move).
- **9222-9230** - CDP proxy for the browser pane; walks the range and gives up quietly
  if all are taken (`src/main/cdp-proxy.ts`).
- **9787** - default `wmux bridge` TCP port for remote control.
- `\\.\pipe\wmux` - the named pipe every CLI call uses. Not a TCP port, but exclusive.

## Common startup failures

**1. `--ignore-scripts` and the fake "hang" at first launch.** Verified against this
lockfile, because the usual telling of this trap does not match what is actually installed
here. Exactly three packages declare install scripts (`hasInstallScript` in
`package-lock.json`): `node-pty`, `electron-winstaller`, `fsevents` (macOS only).
**`electron` 43.0.0 has no `scripts` field at all** - it dropped the postinstall and now
downloads lazily: `node_modules/electron/index.js` checks for `dist/<path.txt>` on first
`require`, and if it is missing spawns `install.js` synchronously, printing
`Downloading Electron binary...`. So:

- `npm ci --ignore-scripts` does **not** permanently break Electron. It defers a ~235 MB
  download to the first thing that launches Electron - typically `npm run dev`, where the
  download happens behind `concurrently`'s interleaved output and reads as a dead hang for
  minutes. That is the fake hang. It is a one-time cost, not a broken tree.
- If that download fails (offline, proxy, corporate TLS), the literal error text is:
  "Electron failed to install correctly. Please delete node_modules/electron and run
  npx install-electron --no manually." (thrown from `node_modules/electron/index.js`).
- `node-pty` 1.1.0 also survives `--ignore-scripts` on win32-x64: its `prebuilds/` folder
  is shipped **inside the npm tarball** (`files` includes `prebuilds/`), and its `install`
  script (`node scripts/prebuild.js || node-gyp rebuild`) only *checks* that
  `prebuilds/win32-x64/` exists and exits 0. `node-gyp` is the fallback branch, not the
  normal path. Confirmed present here: `pty.node`, `conpty.node`,
  `conpty_console_list.node`, `winpty.dll`, `winpty-agent.exe`, and the `conpty/` subdir.

The correct install command is therefore plain, with no flags:

```bash
npm ci
```

If you inherit an `--ignore-scripts` tree and want the download done up front rather than
mid-hang:

```bash
node node_modules/electron/install.js
```

The one thing that genuinely does break: setting `npm_config_build_from_source=true` (or
installing on a platform with no prebuild). `scripts/prebuild.js` then **deletes the
prebuilds** and falls through to `node-gyp rebuild`, which needs MSVC build tools plus
Python `setuptools` and is the reason CI carries a `pip install setuptools` step. Do not
set that variable on this project.

**2. `Error: Cannot find module 'C:\...\wmux\dist\main\index.js'` on a fresh clone.**
`npm run dev` starts Vite and Electron but never compiles the main process, and
`package.json` points `main` at `dist/main/index.js`. Fix:

```bash
npm run build:main
```

Rerun it after every main/preload/CLI edit - the dev script will not.

**3. `npm run dev` hangs with Vite up and no window.** `vite.config.ts` sets
`strictPort: false`, so if 5199 is busy Vite prints `Port 5199 is in use, trying another
one...` and binds 5200. The dev script's `wait-on http://localhost:5199` then polls
forever and Electron never launches. There is no error message - that is the tell. Find
the squatter:

```powershell
netstat -ano | findstr :5199
```

Kill it, or run the two halves separately with `VITE_DEV_PORT` matching what Vite bound.

**4. A blank white Electron window.** `src/main/window-manager.ts` decides by
`!app.isPackaged`: an unpackaged run always tries `http://localhost:5199`, so `electron .`
without Vite gives `ERR_CONNECTION_REFUSED`; a packaged run loads
`dist/renderer/index.html`, which gives `ERR_FILE_NOT_FOUND` if `vite build` never ran.
Fix: start Vite (`npm run dev`) or build the renderer (`npx vite build`).

**5. Launching wmux does nothing - no window, no error.** By design.
`src/main/index.ts` calls `app.requestSingleInstanceLock()`; the loser quits and just
focuses the running instance. This bites hardest when the installed wmux is already
running and you launch a dev build. Fix: give the dev build its own identity.

```powershell
$env:WMUX_INSTANCE = "dev"; npm run dev
```

**6. Every `wmux` CLI call fails with `wmux is not running (could not connect to pipe)`,
or the pipe server retry-loops silently.** Windows named pipes are exclusive. If a zombie
`wmux.exe` still holds `\\.\pipe\wmux`, `src/main/pipe-server.ts` catches `EADDRINUSE`,
probes the pipe, and reschedules `start()` every 500ms with no user-visible error. Fix:

```powershell
Get-Process wmux, electron -ErrorAction SilentlyContinue | Stop-Process -Force
```

**7. Terminals open and immediately die: `Cannot create process, error code: 267`.**
That is Win32 `ERROR_DIRECTORY` from `CreateProcess` - the cwd does not exist. Two known
sources: a POSIX/WSL path restored out of `session.json`, and a directory deleted since
(an agent spawned into a removed git worktree). `resolveSpawnCwd()` in
`src/main/pty-manager.ts` now falls back and logs
`[wmux] cwd does not exist, falling back to <fallback>: <cwd>`. If a bad cwd is stuck in
session state, delete `%APPDATA%\wmux\sessions\session.json` and restart.

**8. wmux launches with no tabs at all.** A corrupt `session.json` is swallowed
(`loadSession()` returns `null`) and restore is capped at 8 windows so a bad file cannot
spawn windows without bound. Look at `%APPDATA%\wmux\sessions\session.json`; deleting it
is safe and costs you only the saved layout.

**9. Window goes Not Responding right after you open a diff pane, and the CLI stops
answering too.** The non-git snapshot fallback used to do a synchronous full-tree walk
plus a full content re-read of up to 2000 files inside `ipcMain.handle`, on a fixed 2s
`setInterval` that could overlap itself - so the main process pinned a core, and because
the same event loop serves the named pipe, every `wmux` command timed out with it.
**Fixed on this branch only** - see "The diff-pane freeze" under Gotchas for exactly what
was fixed and what is still exposed. Workaround on any build without the fix: do not point
a diff surface at a huge non-git directory (a home directory).

**10. `npm test` fails only on CI with `Cannot resize a pty that has already exited`,
thrown outside any test.** node-pty on Windows defers calls made before its socket is up
and replays them on connect; a resize issued right after create could land after
`afterEach` killed the pty, inside node-pty's own callback where no caller can catch it.
Guarded now (the test waits for first output, `resize()` checks `alive`). If you see this
again, suspect a new test that resizes or writes without waiting for the PTY to connect.

**11. `npm run build` (electron-builder) fails with symlink / `EPERM` errors, or
`npm install` drops into `node-gyp`.** Historically the project lived under
`OneDrive - Pulsa`, and a path containing spaces broke `npm link`, `node-gyp`, and
electron-builder's winCodeSign extraction (see `CLAUDE.md`, "Known Build Gotcha"). This
checkout is at `C:\Users\Aadarsh Upadhyay\Desktop\wmux`, which **still contains a space**.
Mitigations already in the repo: `npmRebuild: false`, node-pty prebuilds, icons rasterized
through Electron instead of sharp/resvg, and registry work done via `reg.exe`. If
electron-builder still fails on symlink extraction, either run it elevated / with Windows
Developer Mode on, or use the manual ASAR path documented in `CLAUDE.md`.
Anything you add that shells out must quote paths - `tests/unit/renderer-typecheck.test.ts`
shows the pattern (invoke via `process.execPath` + `node_modules/typescript/bin/tsc`,
never `npx.cmd` with `shell: true`).

**12. Bare `wmux` inside a spawned shell fails with a `^M` / bad interpreter error.**
`src/cli-bin/wmux` is an extensionless bash script and this repo has `core.autocrlf=true`.
`.gitattributes` pins it (`src/cli-bin/wmux text eol=lf`) - if you ever see CRLF there,
the file was written by a tool that ignored gitattributes. Fix:

```bash
git checkout -- src/cli-bin/wmux
```

**13. Terminal renders garbage during fast TUI repaints.** wmux sets
`useConptyDll: true` (`src/main/pty-manager.ts`) to use node-pty's bundled modern
`conpty.dll`, which resolves *relative to the loaded `conpty.node`* - so
`prebuilds/win32-x64/conpty/` must be present next to it. If it is missing you get
`[wmux] spawn with bundled conpty.dll failed, retrying with inbox ConPTY:` and the old
rendering corruption. In packaging this is why `electron-builder.json` has
`asarUnpack: ["node_modules/node-pty/prebuilds/**"]`, and why the manual ASAR path deletes
`node_modules/node-pty/build` first.

**14. Sidebar stuck on "Running" forever; Claude hooks appear to do nothing.**
`dist/cli/wmux-hook.js` is exec'd by bare `node`, which cannot read inside an asar, so it
must ship in `extraResources`. It was missing until 0.29.1 and every hook failed silently.
`tests/unit/packaging.test.ts` guards it now - if that test goes red, do not ship.

## Committing

- Repo-local identity is already set: `user.name=capad`, `user.email=capad.xyz@gmail.com`
  (confirmed via `git config --local --list`). This is the personal-projects identity; do
  not swap it to a work address.
- Integration branch: **`master`** (`origin/HEAD -> origin/master`). There is no `main`.
- Branch naming follows conventional-commit types: `fix/diff-pane-nongit-freeze`,
  i.e. `<type>/<kebab-case-summary>`.
- Commit style, from `git log`: **Conventional Commits with a scope**, lowercase subject,
  issue number in parens at the end. The body explains the mechanism, not the diff.

```text
fix(diff): keep the app responsive when a diff pane watches a non-git cwd (#133)
```

  Other real examples: `feat(agent-state): panes declare blocked/working/idle instead of
  being guessed (#128)`, `chore(release): bump to 0.39.0`,
  `refactor(i18n): one file per locale, keys typed against English (#120)`.
- **No git hooks are installed.** `.git/hooks/` contains only the stock `.sample` files -
  no husky, no lint-staged, no pre-commit. Nothing runs on commit, so nothing can block
  you, and equally nothing checks you: run `npm test` and `npm run typecheck` yourself
  before pushing anything that touches `src/`.
- Do **not** add `Co-Authored-By` trailers.
- Two remotes: `origin` = `https://github.com/capad-xyz/wmux.git` (your fork),
  `upstream` = `https://github.com/amirlehmam/wmux.git` (the original project).
  Note `origin`'s fetch refspec is narrowed to master only
  (`+refs/heads/master:refs/remotes/origin/master`), so `git fetch origin` will never show
  you other people's branches on the fork - that is deliberate, not breakage.
- Feature branches here start with no upstream. First push needs `-u`:

```bash
git push -u origin HEAD
```

## Deployment

Three independent targets. None of them fire on a normal branch push.

**1. App releases -> GitHub Releases.** Trigger: pushing a tag matching `v*`, or a manual
`workflow_dispatch`. Workflow: `.github/workflows/release.yml` on `windows-latest`. It
runs `npm ci` -> `npm test` (a failing test fails the release, deliberately) ->
`npm run build:main` -> `npx vite build` -> `npx electron-builder --win --publish never`,
optionally submits the installer to SignPath for Authenticode signing (skipped silently
when `SIGNPATH_API_TOKEN` / `SIGNPATH_ORGANIZATION_ID` are unset), zips
`release/win-unpacked/`, generates `latest.yml` **after** signing, and publishes
`wmux-<version>-setup.exe`, `wmux-<version>-win-x64.zip`, and `latest.yml` to the release.
Cut one with:

```bash
git tag -a v0.39.2 -m "wmux 0.39.2"
```

then push the tag. Bump `package.json` (and the lockfile's version) in a
`chore(release): bump to <version>` commit first - the workflow reads the version from
`package.json`, not from the tag.

Caveats worth knowing before you trigger it:
- `electron-builder.json` `publish` still points at **`amirlehmam/wmux`**, and
  `resources/app-update.yml` in the installed build says the same. A release cut from the
  `capad-xyz` fork will publish to the fork's Releases via `softprops/action-gh-release`,
  but installed clients still poll `amirlehmam/wmux` for updates. Change both if this fork
  is meant to serve its own updates.
- `latest.yml` must point at the **NSIS installer**, never the zip. A zip in `latest.yml`
  downloads but can never be installed by `NsisUpdater`, which is the endless-update loop
  of issue #96. `tests/unit/release-target.test.ts` guards the NSIS target.
- `CLAUDE.md` documents a **manual ASAR packaging path** as an alternative. Prefer the CI
  tag route; the manual path exists because a path-with-spaces used to break
  electron-builder, and it is where the `--unpack-dir` / rcedit / staging-pollution traps
  live.

**2. winget.** `.github/workflows/winget.yml` runs on `release: [released]` and is gated
by `if: github.repository == 'amirlehmam/wmux'` - **it will never run on the capad-xyz
fork.** It also needs a `WINGET_TOKEN` secret and a one-time manual bootstrap PR into
`microsoft/winget-pkgs` (`winget-releaser` only updates existing packages).

**3. Website (wmux.org / plugin.wmux.org).** Static `site/`, Netlify, config in
`netlify.toml` (`publish = "site/"`, build command is an `echo`). `CLAUDE.md` documents a
manual deploy:

```bash
npx netlify deploy --prod --dir site
```

Whether the Netlify site is *also* wired to auto-deploy on push to this GitHub repo is
configured in the Netlify dashboard, not in the repo - UNVERIFIED from the working tree.
Assume a push to `master` may republish the site, and check the dashboard before touching
`site/` or `netlify.toml`.

**Does a normal push deploy anything?** No. `release.yml` only fires on `v*` tags or
manual dispatch; `winget.yml` only on a published release and only on the upstream repo.
A docs-only branch push (like this RUNBOOK) ships nothing.

**Rollback.** There is no server to roll back. For the app: delete or mark the bad GitHub
Release as a draft so `latest.yml` stops being served, then re-publish the previous
version's `latest.yml` (or re-run the release workflow on the previous tag). Users on a
bad build reinstall from the previous release's zip - it is portable, so extracting over
the old folder is enough. Note the client-side safety net: downloaded updates sit in a
quarantine window (`WMUX_MIN_RELEASE_AGE_DAYS`, default 3 days) and always require an
explicit confirmation click, so a bad release pulled within ~3 days reaches almost nobody.

## Gotchas

**The diff-pane freeze - what is actually true right now.** The trap ("open a diff pane on
a non-git cwd, wmux walks ~2000 files every 2s and the app freezes") is **fixed by commit
`5ba970d` on branch `fix/diff-pane-nongit-freeze`, and that commit is on no other branch**
(`git branch --contains 5ba970d` lists only this branch). `master` does not have it, and
neither does the installed 0.39.1 build - the fix is unreleased. What the fix does:
- `src/renderer/components/Diff/DiffPane.tsx`: the `setInterval(poll, 2000)` became a
  self-scheduling `setTimeout` - the next pass is only queued after the previous one
  resolves, with the delay stretched to `max(2000, elapsed)`, so a slow scan backs off
  instead of stacking.
- `src/main/diff-provider.ts`: the snapshot path is `fs.promises` end to end (no more sync
  I/O inside `ipcMain.handle`); snapshot entries carry `mtimeMs`/`size` and content is only
  re-read when the stat moved; a metadata-only touch refreshes the stored stat so later
  polls return to the cheap skip path; and concurrent scans of the same cwd coalesce onto
  one in-flight promise (`scansInFlight`).
- `tests/unit/diff-provider.test.ts` is new coverage for a previously untested subsystem
  (baseline, modified/added/deleted, mtime-moved-but-content-same, unified diff output,
  concurrent coalescing).

Still true after the fix, by design: the **first** snapshot of a non-git directory still
reads every eligible file (caps: `MAX_SNAPSHOT_FILES = 2000`, `MAX_SNAPSHOT_FILE = 500KB`,
depth 5, `SNAPSHOT_IGNORE` skips `node_modules`/`.git`/`dist`/`build`/`.next`/`__pycache__`/
`.venv`/`venv` and dotdirs), so pointing a diff surface at a home directory is still a slow
first load - it just no longer wedges the app. And every poll still does a `walkDir` to spot
new files. Bottom line: safe on this branch, **still dangerous on `master` and on the
installed build** until this is merged and shipped.

**Dev build vs the installed copy - they share state and will fight.** The installed build
lives at `%LOCALAPPDATA%\Programs\wmux` (`wmux.exe`, `resources/app.asar`,
`resources/app-update.yml`) with CLI shims at `%LOCALAPPDATA%\Programs\wmux\bin\wmux`
and `wmux.cmd` on PATH, both of which just `node ..\resources\cli\wmux.js`. A dev build run
out of this repo shares three things with it:
1. **The single-instance lock** - launch a dev build while the installed one is running and
   the dev build quits and focuses the installed window (failure #5).
2. **The named pipe `\\.\pipe\wmux`** - exclusive; whoever grabs it first owns every
   `wmux` CLI call, including the shims on your PATH. You can end up driving the *installed*
   app while thinking you are testing your build.
3. **`%APPDATA%\wmux`** - `session.json`, `pipe-token`, Electron caches. A dev build can
   overwrite your real saved layout.

The supported fix is a named instance, which suffixes both the pipe and the APPDATA dir
(`src/shared/instance.ts`):

```powershell
$env:WMUX_INSTANCE = "dev"; npm run dev
```

`~/.wmux/config.toml` is **not** namespaced by `WMUX_INSTANCE` - both copies read the same
file, so a config experiment in a dev build changes your installed app's next start too.
And do **not** copy a freshly packed `app.asar` over
`%LOCALAPPDATA%\Programs\wmux\resources\app.asar` to "test quickly": it clobbers your
working install, cannot be done while wmux is running, and leaves the version metadata
lying. `CLAUDE.md`'s hot-swap step targets a local extracted copy, not the installed one.
To test a real package, build the installer (`npm run build`) and install it into a
different directory, or run the portable zip from `release/win-unpacked/`.

**wmux writes into your global Claude Code config on every startup.** `claude-context.ts`
creates/edits `~/.claude/CLAUDE.md` (injects a wmux block), rewrites hooks in
`~/.claude/settings.json`, and copies the orchestrator plugin into
`~/.claude/plugins/cache/`. Running a dev build therefore mutates files outside the repo.
If your global `CLAUDE.md` grows a duplicate or mangled wmux block, that is this code path.

**`npm run lint` is red and that is expected.** It was deliberately left out of CI: there
are pre-existing errors across untouched files that would block every release. A red lint
run is not a broken checkout. Do not "fix" it as part of an unrelated change.

**Vite/esbuild does not typecheck the renderer.** `npm run build` only runs `tsc` over
`tsconfig.node.json`; the renderer goes through esbuild, which strips types without
checking them. That is how 0.35.0 shipped a renderer that threw on first paint
(`Cannot access 'te' before initialization`). The gate now lives *inside the test suite*
(`tests/unit/renderer-typecheck.test.ts`), which is why `npm test` is the real
pre-release check and why CI runs it before building.

**Do not put `baseUrl` back in `tsconfig.json`.** It is deprecated, and `TS5101` aborts
tsc before it reads a single file - which is exactly how the renderer went unchecked for
so long. The comment in the file says so; believe it.

**Version numbers in docs are stale.** `CLAUDE.md` says "Version: 0.6.0" and `README.md`
links `wmux-0.7.10-win-x64.zip`; the real version is `0.39.1` (`package.json`). Trust
`package.json` and the git tags (`v0.39.1` is the latest).

**`tests/e2e/` is empty** (only a `.gitkeep`). Nothing in the suite launches Electron, so
"all tests pass" says nothing about whether the app actually boots. Launch it once
(`npm run dev`) before calling a change done.

**Slow steps, so you do not think something hung:** first `npm ci` downloads ~235 MB of
Electron; `npm run build` runs electron-builder, which downloads its own toolchain on first
use; `npm test` takes 20-40s because two suites spawn real processes.

## Project map

```
src/
  main/               Electron main process: PTY manager, named-pipe server, CDP bridge,
                      agent state, session persistence, updater, claude-context
  renderer/           React 19 UI - components/, hooks/, store/ (Zustand slices), styles/
  preload/            contextBridge, exposes window.wmux
  cli/                wmux.ts (CLI -> named pipe) and wmux-hook.js (Claude Code hooks)
  cli-bin/            Extensionless bash shim + .cmd shim, prepended to PATH in spawned shells
  shared/             Shared types (IPC channels, branded IDs) and instance.ts (pipe/APPDATA identity)
  shell-integration/  PowerShell / bash / cmd prompt hooks that report cwd, git, state
resources/            Runtime assets copied into the package: icons, themes, sounds,
                      shell-integration, cli, wmux-orchestrator plugin, claude-instructions
tests/
  unit/               55 Vitest files - the entire real suite
  e2e/                Empty (.gitkeep only)
site/                 Static landing page (wmux.org) + orchestrator subsite; Netlify
scripts/              build-icons.mjs, gen-notification-sounds.js, take-screenshots.js
docs/                 config.md (config.toml reference), superpowers/, assets/
winget/               winget manifests (bootstrap only; CI updates the package)
dist/                 Build output - gitignored
release/              electron-builder output - gitignored
```
