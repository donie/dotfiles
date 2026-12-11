# Day-to-day use

How to change things on one machine and bring them to the others. For setup
from scratch see `macos-manual.md` or `linux-manual.md`; for the reasoning behind the layout see
`design.md`.

## Making a change

1. Edit, commit, push.
   - Plain files under `home/` are symlinked into `~`, so editing
     `~/.tmux.conf` edits the repo directly.
   - Templates (`*.tmpl`) are rendered copies: edit them in `home/` and run
     `./install` (or `chezmoi apply`).
2. On every other machine: `git -C ~/dotfiles pull && ~/dotfiles/install`.
   `./install` runs `chezmoi init` (reusing the saved role, no prompt) and
   then `chezmoi apply`. `chezmoi update` pulls and applies too, but skips
   `init`: after a change to `home/.chezmoi.toml.tmpl` it warns "config file
   template has changed" until you run `./install` or `chezmoi init`.

## What `./install` does on a machine that's already set up

chezmoi compares the repo with the machine and only acts on differences.

| Change in the repo | What the other machine does |
|---|---|
| Edited a symlinked file | Nothing: `git pull` already changed the file the link points to |
| Added a file under `home/` | Creates the link |
| Edited a template | Rewrites the rendered copy if the result changed |
| Secret-bearing file (`create_`) | Never re-rendered once it exists, so the vault isn't needed |
| Removed a file from `home/` | **Nothing.** The old link stays. List the path in `home/.chezmoiremove` to delete it everywhere, or remove it by hand |

Scripts in `home/.chezmoiscripts/` follow their name prefix:

| Prefix | Ours | Runs |
|---|---|---|
| `run_onchange_` | Homebrew, apt or pacman (Linux), mise tools, fisher, agent skills, vim plugins, macOS settings | When the rendered script changes. Each embeds a checksum of its inputs (Brewfile, apt/pacman list, locales, mise config, vimrc, …), so changing an input reruns it. |
| `run_once_` | dotbot link cleanup, mise install (Linux) | Once per machine |
| `run_after_` | fonts, hostname, login shell | Every apply; they check first and exit when there's nothing to do |

What each machine has run is recorded in `~/.config/chezmoi/chezmoistate.boltdb`.
A new machine runs everything once.

## What never happens automatically

- **Upgrades.** Missing packages get installed; installed ones are never
  upgraded. Run `brew upgrade` (or `brew cu` for casks) and `mise upgrade`;
  on Linux, `sudo apt upgrade` or `sudo pacman -Syu`, and `mise self-update`.
  Exception: on Arch, installing a missing package always runs a full
  `pacman -Syu`, because Arch doesn't support partial upgrades.
  mise entries set to `latest` mean "newest at install time", so machines
  drift until each one upgrades; pin a version where it matters.
- **Uninstalls.** Removing a line from a Brewfile or the mise config leaves the
  package installed. To find leftovers:
  - Homebrew: `cat ~/dotfiles/packages/Brewfile* | brew bundle cleanup --file=-`
    (add `--force` to remove). It also lists App Store apps that are still
    installed but no longer in any Brewfile (e.g. apps removed from the
    store); skip `--force` if you want to keep those.
  - apt or pacman: `sudo apt remove <package>` or `sudo pacman -Rs <package>`
    by hand; the lists are short.
  - mise: `mise prune` removes versions no config uses.
- **Removed configs.** See the table above.

## Terraform per project

Terraform is not installed by the global mise config. In a Terraform project,
run `mise use terraform@<version>` with the version the project or its CI uses,
then commit the resulting `mise.toml`. In an existing project with a pin, run
`mise install` to install that version. Mise shares downloaded versions across
projects, so uninstalling a version means projects pinned to it must reinstall it.

## Previewing

- `chezmoi diff`: exact changes to files.
- `chezmoi status`: short list. ` R` lines for `run_after_` scripts are normal.
- `./install --dry-run --verbose`: everything, without changing anything.
- `chezmoi verify --exclude scripts`: exits 0 when every managed file matches.

## Machine role and hostname

- Asked once by `chezmoi init` and stored in `~/.config/chezmoi/chezmoi.toml`.
- The role prompt accepts any unique abbreviation and continues as soon as
  the input is unambiguous: `mac-w` already means `mac-work`, `d` means
  `devbox`. Check the result with
  `grep -A3 '\[data\]' ~/.config/chezmoi/chezmoi.toml`.
- To change either later:
  `chezmoi init --source ~/dotfiles --promptChoice "Machine role=<role>" --promptString "Hostname=<name>"`,
  then `./install`. Packages installed for the old role stay installed.

## Periodic checks

- **Post-quantum SSH** (after each macOS update, otherwise about monthly):
  run `ssh-pq-check` and act on it as `post-quantum-ssh.md` describes. It
  shows whether Apple's ssh defaults to ML-KEM yet (then the
  `KexAlgorithms` override can go), whether GitHub accepts ML-DSA keys, and
  the state of each server in `~/.ssh/config.d/`.

## mpv

mpv on the Macs is built from source by `build-mpv` (`~/_runtime/bin`), not
taken from Homebrew: the formula has no `.app` bundle, so it gives no Finder
double-click, no custom icon and no stable code signature. The config is the
repo's `mpv/` directory, linked whole to `~/.config/mpv`.

- **Updating**: run `build-mpv`. It builds the latest release tag, installs
  `/Applications/mpv.app` and signs it with the self-signed `mpv-local`
  certificate (created in the login keychain on first run), so macOS keeps
  mpv's folder permissions across rebuilds. Quit mpv first.
- **`build-mpv --master`** builds the tip of master, for a feature or fix that
  isn't released yet. Releases are the default because master carries
  regressions that are fixed before the next tag: the Finder-open race that
  once needed a local patch only ever existed on master. The next plain
  `build-mpv` goes back to the latest release.
- **Why `brew "mpv"` is in the Brewfiles**: the app links Homebrew's ffmpeg,
  libplacebo and the rest in place. Having the formula installed stops
  `brew autoremove` from deleting them. It also means `mpv` in a terminal is
  Homebrew's build, which reads the same config; the self-built binary is
  `/Applications/mpv.app/Contents/MacOS/mpv`. `build-mpv` installs its own
  build tools (meson and so on) from what the formula declares.
- **Local patches**: put `NNNN-name.patch` files in `mpv/patches/` and
  `build-mpv` applies them to the fresh checkout on every build. Start each
  with a header saying why it exists and how to tell when it can go, and
  include a line `Upstream base for this patch: <commit>`. The script warns
  when a patch is already present upstream, lists the upstream commits that
  touched the patched files since that base (a fix written differently from
  yours won't be detected any other way), and stops if a patch no longer
  applies. Generate the diff with `git diff HEAD -- <file>` in
  `~/_runtime/mpv`.
- **Scripts**: uosc and thumbfast are vendored in `mpv/scripts/`. Update uosc
  with its own updater (`#` in mpv) or from a release zip, then review the
  diff; only the macOS `ziggy` helper is tracked. The folder playlist comes
  from mpv's own `autocreate-playlist`, not a script.
  One local edit is carried in uosc: `lib/utils.lua` caps the idle screen's
  icon and caption (search for "Local change"), because uosc sizes them as a
  fixed share of the window and has no option for it. A uosc update
  overwrites it; re-apply it from the diff if the idle screen looks
  oversized again.
- **`mpv.conf` holds only non-defaults.** Before adding a line, check
  `mpv --list-options | grep <name>`; restating a default just hides later
  upstream improvements. Window sizes on a Retina display are in pixels, not
  points, so sizes are given as a share of the screen (`autofit-smaller`
  also sets the size of the idle window).
- **Resume history** (`q` saves the position) is in
  `~/.local/state/mpv/watch_later`, outside the repo on purpose.
- **Leftovers from the old setup**, safe to remove by hand:
  `sudo rm /usr/local/bin/mpv` (a hand-made symlink to the app that never
  wins, because Homebrew's `mpv` comes first in `PATH`), and `brew uninstall luajit-openresty dylibbundler` if nothing
  else uses them.

## Troubleshooting

- **A Homebrew tap fails with a GitHub login prompt** ("Invalid username or
  token", "could not read Username"): the tap's repository most likely no
  longer exists. GitHub asks for credentials instead of answering 404 for
  missing repos over HTTPS. Check with `gh api repos/<owner>/homebrew-<tap>`
  and drop or replace the tap.
- **`brew bundle check` says a formula "needs to be installed or updated"**
  when it is installed: it counts outdated packages as unsatisfied.
  `./install` uses `--no-upgrade` and won't touch them.
- **`mas` says "No apps found in the App Store for ADAM ID"**: the app was
  removed from the store (or isn't sold in your region). Drop it from the
  Brewfile; an already installed copy keeps working.
- **A cask fails with "It seems there is already an App at …"**: the app was
  installed outside Homebrew. `brew install --cask --adopt <name>` makes
  Homebrew manage it; if versions differ, delete the app first.
- **A cask is "unavailable: No Cask with this name exists"**: Homebrew removed
  or renamed it. `brew search --cask <name>` for a successor, or drop it.
- **Fonts are skipped with "probably not downloaded from iCloud"**: mark the
  fonts folder Keep Downloaded (see `macos-manual.md`) and rerun `./install`.
- **A mise tool fails on Linux with "unsupported env: linux/arm64"** (or
  amd64): the tool's registry entry doesn't list a build for that platform,
  even if upstream ships one. Check the release assets
  (`gh release view --repo <owner>/<repo>`); if the build is there, use the
  `github:<owner>/<repo>` backend, which reads the release directly. If
  there's no build and mise falls back to `cargo install` ("cargo may be
  required"), the tool belongs in the dev set, which has Rust (`tokei` is
  there for this reason).
- **apt hangs during `./install`**: a package is asking a configuration
  question. The apt script runs apt-get with `DEBIAN_FRONTEND=noninteractive`
  through `sudo env`, because sudo drops it from the environment otherwise.
  If it happens anyway, answer in another terminal or kill the `dialog`
  process, then run `sudo dpkg --configure -a`.
- **A script failed midway**: fix the cause and rerun `./install`. Scripts are
  idempotent, and chezmoi only records a `run_onchange_` script as done when
  it succeeds, so a failed one runs again.
- **Some Homebrew entries failed** (App Store not signed in, a network
  error): the Homebrew script only warns, so it counts as done and won't rerun
  until a Brewfile changes. Retry by hand:
  `cat ~/dotfiles/packages/Brewfile ~/dotfiles/packages/Brewfile.<personal|work> | brew bundle install --no-upgrade --file=-`
- **A third-party installer added a PATH line to Fish**: `~/.config/fish/config.fish`
  is symlinked into this repo, so `git diff` can show the installer's edit.
  Remove only its lines, then run `set --show fish_user_paths` in Fish.
  If the unwanted directory is still in the universal list, remove its
  specific index with `set -eU fish_user_paths[N]` (replace `N` with the
  displayed index). Open a new terminal to verify; a shell started inside an
  old session can still inherit stale PATH state.
- **`git status` shows pi's `settings.json` modified only by changelog
  versions** (e.g. right after cloning or pulling): the `pi-settings` Git
  filter isn't registered in this clone yet. Run `./install`; a chezmoi script
  registers it, then `git status` is clean again. If pi shows its changelog
  once after a pull, that's because the repo copy carries no version keys; pi
  writes them back and the filter keeps them out of Git.
- **`git status` (or the fish prompt's `*1`) shows pi's `settings.json`
  modified, but `git diff` is empty**: Git treats a file whose size differs
  from the one recorded in the index as modified without running the clean
  filter; `git diff` does run it and finds nothing. It happens after a pull,
  or when pi rewrites a version key with a different length. Run
  `git add home/dot_pi/agent/settings.json`: it stages nothing, only records
  the new size.
- **`mas` fails on Pages, Keynote or Numbers**: new Macs ship with them, but
  the preinstalled copy isn't always tied to the Apple ID, and mas can't
  install apps missing from the account's purchase history. They're left out
  of the Brewfile for that reason; get them from the App Store by hand if a
  Mac lacks them.
- **The Claude Code status line shows `weekly: — (usage api unavailable)`**:
  the script couldn't get usage data. It reads the OAuth token from
  `$CLAUDE_CODE_OAUTH_TOKEN`, the macOS keychain or
  `~/.claude/.credentials.json`. After a failed API call it waits 5 minutes
  before retrying (`/tmp/claude/statusline-usage-backoff`). A missing token
  doesn't start that wait, so the row fills in on the first render after
  `/login`. To retry at once, delete the backoff file. The `—%` context bar and
  `$0.00` cost are normal in a session that hasn't sent a message yet.
