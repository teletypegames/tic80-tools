# tic80-tools

CI/CD templates for [TIC-80](https://tic80.com) (Lua) game projects.

- `example-claude.md` → `CLAUDE.md` and `example-assets-readme.md` → `assets_src/README.md`: a new game's graphics are `.aseprite` sources in `assets_src/` that WarpEngine Paint exports (`warpengine-paint`, the ttg plugin's `we-game-graphics` skill); never hand-written graphics data
- `example-makefile.make` — project Makefile: the shared targets
  (`build`, `run`, `check`, `web`, `clean`, see below) plus `minify`,
  `binaries`, `watch`, `lint`, `docs`, `import_assets`, `export_assets` and
  `install_precommit_hook`.
- `.woodpecker.yaml` (written by New Game, not kept here) — a one-line
  marker (`platform: tic80`): the full pipeline (version → lint → minify → docs → export → binaries →
  artifact → publish) is served by the update server's Woodpecker
  configuration extension — preview it with
  `curl "https://teletypegames.org/build/config?platform=tic80"`.
- `example-tasks.json` — VS Code `.vscode/tasks.json`: `build`, `lint` and
  `export assets` as `warpengine` tasks, and `run (TIC-80)` (`make run`, a
  local `tic80`).

- `hello/` and `warp-template.json` — the Hello World a new game starts from: *WarpEngine:
  New Game* in the toolbox (1.2.0 or later) copies `hello/inc/main.lua`, `hello/.luacheckrc`
  and `hello/hello.inc` as `<name>.inc` (the order file the Makefile and the pipeline read),
  and writes the header `inc/meta/meta.header.lua` with your title and author. Its `-- tags:` line holds the
  catalog's named tags (`-- tags: origin=original, content=ai_assisted` on teletypegames.org; see `CLAUDE.md`).

## Dev container

`warp-template.json` has a `devcontainer` key that the WarpEngine Toolbox reads
(an older toolbox ignores it): a new project gets `.devcontainer/` from
`example-devcontainer.json` and `example-devcontainer.Dockerfile` — the CI
builder image the host names (`{builderImage}`) plus git and a `dev` user —
so a computer with only Docker builds with the same toolchain as the pipeline.
The tasks of `example-devcontainer-tasks.json` are merged into
`.vscode/tasks.json`: `dev image` builds the container image, `play` builds the
game and plays it in the host's web runtime. The tic80pro image has TIC-80 and Lua; the dev container adds `luacheck` for `make lint`. The TIC-80 window does not open in the container: `run (TIC-80)` builds there and runs `make run` (a local `tic80`).
The container editor gets its extensions from `example-devcontainer.json`: the WarpEngine Toolbox, Makefile Tools (its configure prompts off; the Toolbox tasks build) and the Lua language server (`sumneko.lua`, the TIC-80 API as known globals) and Lua Minify for the cart's size limit. It also mounts the computer's Docker socket, with the Docker CLI in the image and `dev` in the socket's group, so the Toolbox lists, starts and restarts the local engine's containers from inside the container.
For an existing game repo, *WarpEngine: Add Dev Container* adds it and merges
the tasks, keeping yours.

## Makefile contract

The Makefile has the targets every WarpEngine template shares: `build`, `run`, `check` (local checks; the CI runs only the checks the marker turns on),
`clean`, `web` (TIC-80's HTML export unpacked into `dist/web`). `warp-engine check makefile` of the
[WarpEngine CLI](https://wiki.teletypegames.org/godoc/warp-engine-cli/latest/cmd/warp-engine/)
checks a project against it. `check` runs `lint` where `luacheck` is
installed (the dev container has it; the CI lints in a step of its own) and builds
the cartridge.

## Usage in a game repo

1. Copy `example-makefile.make` to `Makefile` and set `PROJECT`
   (the cartridge is built as `$(PROJECT).lua` from the file list in
   `$(PROJECT).inc`).
2. Create `.woodpecker.yaml` with the line `platform: tic80` (a one-line
   marker — the pipeline itself is served by the update server; add
   `name:` when the software name differs from the repo name) and add
   the `application_token` secret in Woodpecker (an ApplicationToken
   with the `update` + `upload` scopes, created in the admin).
3. Copy `example-tasks.json` to `.vscode/tasks.json` (its tasks run the
   Makefile targets; nothing to rename).

The served pipeline uploads `$(PROJECT)-$(VERSION).lua`, `.tic`, `.html.zip`,
`-docs.zip` and the native player zips (`-win-x64.zip`,
`-linux-x64.zip`, `-mac-x64.zip`) via `/build/upload`, then triggers
`/build/publish?platform=tic80&name=$(PROJECT)&version=$(VERSION)`. The API's
`BinaryAttachment` concern picks up the `<name>-<version>-<slug>.zip`
files automatically and registers them as `win_x64` / `linux_x64` /
`mac_x64` release assets.

## Native binaries

`make binaries VERSION=x.y` runs TIC-80's `export win / linux / mac`,
which produces self-contained players with the cart baked in. Two
things to know:

- The player templates are **downloaded from tic80.com at export
  time**, so the CI step needs network access (the Woodpecker steps
  have it — the same way the artifact step reaches the API).
- All upstream players are x86-64 — the mac binary is Intel-only
  (runs via Rosetta on Apple Silicon), hence the `mac-x64` slug.

Each binary is zipped with a single `$(PROJECT)-$(VERSION)-<slug>/`
root folder; the zip is created on unix so the executable bit
survives.

Detailed documentation lives on the wiki: `/development/tic80`.
