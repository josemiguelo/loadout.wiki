# A day with loadout

What living with declared loadouts actually looks like — a composite day
across a small fleet (an Omarchy laptop, a work Mac), using the author's
[live repo](https://github.com/josemiguelo/.dotfiles) as the setting.

## Morning: where does this machine stand?

Bare `loadout` on a terminal opens the home screen: on the left, this
machine and its five subjects (four in a repo without dotfiles), each with
its verdict; on the right, the chosen subject's list:

```
 loadout                    1.0.0 │  Programs                                  59 installed · 1 missing
                                  │
 t2-macbook-omarchy               │ > filter
 linux/omarchy · x86_64           │
                                  │  ◉ × workmux                                  missing · via brew-tap
 Machine ──────────────────────── │    ✓ 1password                                             8.12.40
                                  │    ✓ atuin                                                 18.23.0
   × programs               59/60 │    ✓ bat                                                    0.26.0
   ● scripts                44/45 │    ✓ btop                                                    1.4.6
   ● configs            1 drifted │    …
   ● remote                   176 │
   ● fleet             13 drifted │
                                  │
 Runs ─────────────────────────── │
                                  │
   None                           │
                                  │
 ↑↓ subject • enter/l open the list • tab focus • ctrl+p commands • ctrl+g help • q quit
```

It opens on the last observed state, then re-checks the machine (like
`machine status`, a few seconds) and asks the remotes (like `machine outdated`); each
subject's spinner stops as soon as its own answer is in, so programs don't
wait for the slowest script. Moving in the sidebar (`↑↓`/`jk`, or `1`–`5`)
switches the list at once; `l` or enter goes into it, `h` or `esc` comes
back. In a list, `space` ticks a row, `a` ticks them all, `u` none, `/`
filters, and **enter acts**: it asks first, then runs what you ticked.
Missing programs, pending scripts and drifted configs come ticked
already, so the usual morning is enter, then `y`. `i` opens the
**inspector** on the row you're on: the program, script or config as
`loadout program explain` resolves it, the file that declares it, and its verdict
on this machine and on every other.

A confirmed action runs as the loadout command it stands for, in a
**terminal inside the screen**, below the list. It's a real terminal: a
sudo password prompt or a package manager's question is answered right
there, and `Ctrl-C` stops the command, not loadout. `ctrl+]` leaves it for
the rest of the screen while it runs. When it ends, a toast says how it
went, the lists update, and the output stays where it is: `↑↓`,
`ctrl+u`/`ctrl+d` and `gg`/`G` scroll it, as in vim and less, `z` gives it
the whole pane, `esc` closes it. One command runs at a time. The sidebar's
**Runs** keeps this session's: enter on one shows its output again.
Quitting with `q` (`esc` never quits) gives your terminal back exactly as
it was before you opened loadout.

`tab` moves between the sidebar, the list and the terminal; `pgup`/`pgdn`
and `ctrl+u`/`ctrl+d` move a page or half a page. ctrl+p opens a command
palette with every verb and subject and its key, ctrl+g lists every key,
and the mouse works too (click a subject, a row or a run; the wheel
scrolls). In a window narrower than 100 columns the screen shows one page
at a time, the way a website's sidebar folds away on a phone: the
sidebar, a subject's list or a run, under a breadcrumb (`loadout ›
programs`); enter or `l` goes in, `esc` or `h` comes back.

`[` and `]` go over the rows instead of through them, landing on the
next thing that heads a list: inside the `remote` list that's the next
group — `brew`, then `mise-tools`, then `antidote-plugins`.

The capitals are machine-wide verbs that ask first and run in the same
terminal: `S` sync, `C` set up this machine, `U` self upgrade; `r`
re-checks. After `U`, or an `S` that upgraded loadout, the screen ends and
says so, since the binary on disk is now a different version: run
`loadout` again to open the new one. Every row is a command's answer and
every key runs a command, so the rest of this page is those commands.

`t` flips between the light and dark palettes when loadout reads your
terminal wrong. Some terminals — a tmux popup, for one — never tell
anyone their background colour, and there loadout would get it wrong
every time. Tell it once instead:

```sh
export LOADOUT_THEME=light   # or dark
```

The `machine status` behind the programs and scripts subjects:

```console
$ loadout machine status
machine t2-macbook-omarchy │ linux/omarchy │ x86_64

  PROGRAM               STATUS       VERSION
  ✔  git                installed    2.55.0
  ✔  kitty              installed    0.48.2
╭────────────────────────────────────────────╮
│ ✘  workmux            missing      -       │
╰────────────────────────────────────────────╯

  SCRIPT                STATUS
  ✔  dotfiles-push      done
╭───────────────────────────────────────────────────────────────╮
│ ✘  dotfiles-pull      pending                                 │
│      missing: dotfiles source is 2 commit(s) behind origin    │
╰───────────────────────────────────────────────────────────────╯
  ✔  setup-git          done

  CONFIG                STATUS
  ✔  kitty              applied
╭───────────────────────────────╮
│ ✘  zsh                drifted │
│      .config/zsh/.zshrc       │
╰───────────────────────────────╯

State written to …/machines/state/t2-macbook-omarchy.json
```

Rows that aren't settled are boxed, amber for "not yet", red for "missing"
— consecutive ones share a box, and a failing check's explanation rides
inside the box with the row it explains. `machine diff` does the same for drift
across the fleet.

The CONFIG table is your dotfiles, when the repo holds them (see
[Repo layout](Repo-Layout#configs)): a config is **drifted** when
`loadout config apply` would change one of its files, and the box lists which.

A third verdict exists for the case where loadout could not ask at all. If
the tool a check goes through isn't there — `brew` missing from this
shell's PATH, say — those programs are **not checked**, never "missing",
and one line after the table says why:

```console
 ⚠  brew is not on PATH — 22 program(s) not checked  (atuin, bat, fd, …)
```

The difference matters: "missing" would offer to install 22 things that
are already installed.

One table answers "is this machine carrying its declared loadout?" — every
program's check re-asked (concurrently, a few seconds), every script's check
too, with failing checks explaining *what exactly* is off. Nothing here
touched the network except the checks you explicitly wrote to (the
`dotfiles-pull` fetch is throttled to once per 6h and silent offline). The
state file is written as a side effect — that's the machine publishing its
reality.

Two kinds of drift just surfaced: a program this machine should carry but
doesn't (`workmux` was added to the fleet's loadout yesterday, on the other
machine), and dotfiles edited elsewhere that haven't landed here.

## Converge it

The missing program — the `programs` list has it at the top, ticked, with
what would install it; enter plans it (dependencies first, like
`program install`), asks, and installs it in the terminal below:

```
  Programs                                  59 installed · 1 missing
 > filter

  ◉ × workmux                                  missing · via brew-tap
    ✓ 1password                                             8.12.40
    ✓ atuin                                                 18.23.0
```

From a shell, the same act is the targeted installer:

```console
$ loadout program install workmux
Plan for t2-macbook-omarchy:
  = tmux      3.7
  + workmux   [brew-tap] .loadout/brew-taps.ts install raine/workmux raine/workmux/workmux

Proceed? [y/N] y
```

When an install fails, whatever depends on it isn't tried: the run names
what it skipped and why, and exits 1.

```console
 ✔  0/2 programs installed
 ✘  failed installs: tmux
 ✘  skipped installs: workmux (needs tmux)
```

The drifted scripts — the `scripts` subject, a list of this machine's
maintenance loadout (setup-only bootstraps never appear), each script with
the verdict the last observation wrote down and the unfinished ones
already ticked:

```
  Scripts                                                      44 done · 1 pending
 > filter

  ◉ ● dotfiles-pull  pull dotfiles source when behind its origin           pending
  ○ ✓ dotfiles-push  push dotfiles source when ahead of its origin            done
  ○ ✓ setup-git      git identity and defaults                                done
```

`space` ticks or unticks the script you're on — a done one too, which is
how you force a re-run — `a` ticks them all, `u` unticks them all, and
enter asks before running them in manifest order (`dotfiles-push` runs
after `dotfiles-pull`, so ticking both pulls, then pushes):

```
╭───────────────────────────────────────────────────────────────────╮
│ Run scripts                                                1 step │
│                                                                   │
│ These scripts will run, in order:                                 │
│                                                                   │
│  dotfiles-pull  pull dotfiles source when behind its origin       │
│                                                                   │
│                                                 Run      Cancel   │
│                                                                   │
│ ←→ choose · enter press · y run · esc cancel                      │
╰───────────────────────────────────────────────────────────────────╯
```

`←`/`→` pick a button and enter presses it; `y` runs, `n` or `esc`
cancels. Run starts `loadout script run dotfiles-pull --force` in the terminal
under the list:

```
├──────────────────────────────────────────────────────────────────────────────
│  Run                          loadout script run dotfiles-pull --force ✓ done 2s
│  ✔  ran dotfiles-pull (exit 0)
│ State updated.
│  !  still not done: dotfiles-pull (dotfiles source is 1 commit(s) behind origin)
```

The check decides, not the exit code: a script that still fails its
check is named, with what the check printed. The list updates as soon as
the command ends.

To ask without running anything, `loadout script check` runs scripts' checks
alone, with this machine's options (`--all` for every one it runs), and
writes nothing:

```console
$ loadout script check dotfiles-pull dotfiles-push
 ✘  dotfiles-pull  not done
      missing: dotfiles source is 1 commit(s) behind origin
 ✔  dotfiles-push  done
```

Then publish, so the fleet sees this machine is whole again:

```console
$ loadout machine sync      # pull --rebase → apply configs → refresh state → commit ONLY machines/state/<me>.json → push
```

On another machine, the same `machine sync` is how your changes arrive. It
applies the configs, then names what's still left for this machine to
install or run:

```console
$ loadout machine sync
 ✔  configs applied
 ⚠  1 program missing · 2 scripts not done  (run: loadout)
 ✔  committed machines/state/t2-macbook.json
 ✔  pushed
```

`machine sync` is cron-safe: when nothing changed, nothing is committed (with
[tool folders](Repo-Layout#files-outside-home), a pending `/` config makes it
ask for your sudo password). A config
file you edited on this machine stops it before anything is written, since
only you know which version wins:

```console
error: 1 config file(s) edited on this machine: .config/zsh/.zshrc — keep your edits with `loadout chezmoi re-add`, or replace them with `loadout config apply --force`
```

Both converge commands take `--all` when you want the whole membership
rather than names: `loadout program install --all` installs every program this
machine maps (no scripts — that's `machine new`'s job), and
`loadout script run --all` runs every script it opted into, still check-gated.
Neither *upgrades* anything: converging installs what's missing, and moving
an installed program to a newer version is a different verb — `installer upgrade`,
in the weekly section below.

## Adding gear to the loadout

A new tool crosses your feed. The loop, start to finish:

1. Declare it — a few lines, usually in the file beside its config
   ([workmux's](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/workmux/.workmux.loadout.ts)
   is a description, a `dependsOn` and the `brew-tap` installer called
   with its tap; the check and the binary it needs come from the
   installer).

   ```ts
   import { program } from "loadout";
   import { withBrewTap } from "../.homebrew/.homebrew.loadout.ts";
   import { tmux } from "../tmux/.tmux.loadout.ts";

   export const workmux = program("workmux", {
     description: "git worktrees + tmux windows for parallel agent sessions",
     dependsOn: [tmux],
     canBeInstalled: [withBrewTap({ tap: "raine/workmux" })],
   });
   ```
2. Equip the fleet — install it in the profile(s) it belongs to
   ([`machines/profiles/`](https://github.com/josemiguelo/.dotfiles/tree/master/machines/profiles)):
   add it to the `withBrewTap` call of `omarchy` and `macos` (your editor
   imports it as you type the name):

   ```ts
   withBrewTap(workmux, terraform),
   ```

   Every current *and future* machine extending them now carries it. Then `loadout repo compile`.
3. Trust nothing — `loadout program explain workmux` shows exactly what the engine
   resolved (including whether its installer is one of loadout's built-ins or
   your repo's own — `loadout installer list brew-tap` prints its commands
   either way); `loadout program install workmux --dry-run` shows exactly what would
   run.

   ```console
   $ loadout program explain workmux
   program workmux  — git worktrees + tmux windows for parallel agent sessions
     versionCommand           (none — status will always be 'unknown')
     dependsOn                tmux
     installCommand.brew-tap  file:.loadout/brew-taps.ts install raine/workmux raine/workmux/workmux  [installer: brew-tap (repo)]   <- t2-macbook-omarchy
     checkCommand.brew-tap    brew list --versions workmux  =~ /([0-9]+\.[0-9][0-9.]*)/
     neededBinary.brew-tap    brew
     observed                 missing  (machines/state/t2-macbook-omarchy.json)
   ```

4. `loadout program install workmux`, then commit the change — the manifests and
   `loadout.lock.json` together. Other machines pick it up at their next
   `machine sync` and show it `missing` until they converge — visible drift, never
   silent divergence.

## Weekly-ish: what do the remotes offer?

```console
$ loadout machine outdated
 ↑  omarchy  168 updates · 2 in your loadout  loadout installer upgrade omarchy  →  omarchy update -y
 ↑  brew     6 updates · 4 in your loadout    loadout installer upgrade brew  →  brew upgrade

 PROGRAM   CURRENT  CANDIDATE  SOURCE
 ↑  brave  1.82.1   -> 1.82.3  [omarchy-aur]
 ↑  kitty  0.48.2   -> 0.49.0  [omarchy]
 ↑  loadout  1.0.0  -> 1.0.1   [release]
```

`outdated` is the one command whose job is asking the outside world — each
installer asked once for everything it manages, your repo's own
[custom `outdated` sources](Writing-Your-Manifest#custom-outdated-sources),
plus the tool itself as a row (loadout is part of the loadout). The top
lines count each package manager's whole answer, and the table lists only
what your loadout declares. Converging never moves these: a newer version of
something already installed is not `machine new`'s or `program install --all`'s
job, since both only install what's missing. Status also nags in its footer
when the binary falls behind, so even this is hard to miss.

### Acting on it

Programs move a **whole mechanism at a time**:

```console
$ loadout installer upgrade omarchy omarchy-aur brew
Upgrade on t2-macbook-omarchy:
  ↑ [omarchy] omarchy update -y
      covers 45 mapped program(s): 1password, anydesk, atuin, bat, …
  ↑ [brew] PATH="/home/linuxbrew/.linuxbrew/bin:$PATH"; export PATH; brew upgrade
      covers 6 mapped program(s): awscli, just, scrcpy, …

  This upgrades everything each mechanism manages — including packages loadout doesn't declare.
Proceed? [y/N]
```

There is deliberately no `loadout installer upgrade kitty`: partial upgrades are
unsupported on Arch, discouraged on Fedora and pointless elsewhere, since the
package manager resolves its own transaction anyway — naming a program is an
error pointing at its mechanism. Mechanisms that share a command
(`omarchy` and `omarchy-aur` both run `omarchy update -y`) are one
step, named by the tool you know — `[omarchy]`; `--all` takes every
mechanism this machine maps, and only those — a machine whose loadout
never touches brew can't run `brew upgrade` by accident. Afterwards every
mapped program is re-checked and the state file rewritten, because the
transaction moved what it moved.

Custom sources go the other way. A pin in mise's config or a plugin clone
shares nothing with its neighbours, so a source that declares
an `upgrade` with `{item}` updates **one row at a time** — the
[mise-tools source](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/mise/.loadout/outdated-tools.ts)
moves a single pin to the newest release *within its major* (ruby 3.4.8 →
3.4.10, never 4.x — crossing a major is a decision, not an update). When
another tool owns the pins, the row hands the update back to it: the live
repo's
[nvim-plugins](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/nvim/.nvim.loadout.ts)
asks lazy.nvim to move one plugin, lockfile and all. A source with no
`upgrade` at all keeps read-only rows — it reports, and the fix is yours.

The home screen puts both under one list, grouped by **what will act**.
Open `remote`: each package manager gets a heading with everything it
reported — not only your programs — and the exact sweep it would run;
your declared programs sit under it, and an amber line names what else the
sweep would touch — enter on it opens the whole list. That line is the
point: ticking `omarchy` means *those 168*, and the screen says so before
you press enter. Custom sources follow, one tick per item or the heading's
tick for all of them at once; rows that nothing can move show `–` where
the tick would be.
`space` ticks, `a` ticks everything, `u` clears:

```
  Remote                       omarchy 168 · brew 6 · 3 more · mise-tools 2
 > filter

  ▾ ◉ omarchy  168 updates · 2 in your loadout          omarchy update -y
      ↑ brave     1.82.1  → 1.82.3
      ↑ kitty     0.48.2  → 0.49.0
      ⋯ 166 more not in your loadout · enter lists them

  ▾ ○ brew     6 updates · 4 in your loadout            brew upgrade
      ↑ just      1.40.0  → 1.41.0
      ↑ yq        4.47.1  → 4.47.2
      ⋯ 2 more not in your loadout · enter lists them

  ▾ ○ tmux-plugins
    ○ ↑ tpack     27172d5 → 1f8b694                 2 commit(s) behind ↗

  ▾ ○ mise-tools
    ◉ ↑ ruby      3.4.8   → 3.4.10
    ○ ↑ node      22.11.0 → 22.12.0

  ▾ ○ nvim-plugins
    ○ ↑ gitsigns.nvim  5eb287f → 8d79f24             2 commit(s) behind ↗
```

The list's title leads with the managers that have work, because each of
those is one command; everything that takes an update of its own is
counted after it.

A row marked `↗` has a page about the change — for a git plugin, the
GitHub compare of the two commits — and `K` opens it in your browser
before you decide, the way `K` does in lazy.nvim. A long list folds:
`h` on any row of a group tucks it behind its heading (`▸ omarchy`), and
`l` on the heading opens it again.

`loadout machine outdated` prints the same per-tool lines first, so the shell
answer to "how far behind is this machine, all of it?" is one command.

Enter asks first, one line per step:

```
╭────────────────────────────────────────────────────────────────────╮
│ Upgrade                                                    2 steps │
│                                                                    │
│ These will upgrade, in order:                                      │
│                                                                    │
│  omarchy     all 168 packages · 2 in your loadout                  │
│              ⋯ 166 more not in your loadout  · enter lists them    │
│  mise-tools  ruby 3.4.8 → 3.4.10                                   │
│                                                                    │
│                                                  Run      Cancel   │
│                                                                    │
│ ←→ choose · enter press · y run · esc cancel                       │
╰────────────────────────────────────────────────────────────────────╯
```

Run starts `loadout installer upgrade` in the terminal under the list (a custom
source's rows go as `--item mise-tools/ruby`), which prints the exact
commands first:

```console
$ loadout installer upgrade omarchy --item mise-tools/ruby --yes
Upgrade on t2-macbook-omarchy:
  ↑ [omarchy] omarchy update -y
      covers 45 mapped program(s): 1password, anydesk, atuin, bat, …
  ↑ [mise-tools: ruby] .loadout/outdated-tools.ts update ruby

A step needs your sudo password.
[sudo] password for jose:
 ✔ omarchy  3m12s
 ✔ mise-tools: ruby  41s

 ✔  2 declared program(s) changed version
      brave  1.82.1 -> 1.82.3
      kitty  0.48.2 -> 0.49.0
Full output: /home/jose/.local/state/loadout/runs/2026-11-27-14-02-11.log
```

sudo asks for its password once, before the first step that needs it, and
a package manager's own questions (a reboot prompt, a conflict) wait for
your answer, right in that terminal. When it ends, the upgraded ticks
clear and `remote` asks again.

The tool itself is `loadout self upgrade` (or `U` on the home screen): it
needs no repo, so it works even when a version floor refuses everything
else.

## New machine day

The payoff for all the declaring. On a fresh Mac:

```console
$ curl -fsSL https://raw.githubusercontent.com/josemiguelo/loadout/master/install.sh | sh
$ git clone git@github.com:you/dotfiles.git ~/.local/share/chezmoi
$ export LOADOUT_REPO=$HOME/.local/share/chezmoi     # into your shell profile
$ loadout machine new
$ loadout machine sync
```

The machine was declared first, compiled and pushed with the lock: one
line, because it's standard issue —

```ts
machine("new-mac", { extends: [macos] });
```

— its whole loadout comes from the macos profile in
[machines/profiles/](https://github.com/josemiguelo/.dotfiles/tree/master/machines/profiles),
and the machine gets a file of its own, `machines/new-mac.loadout.ts`.
The new machine itself compiles nothing: it reads the committed lock.
`machine new` refuses to start if anything is unmapped or a required
package manager is missing — errors before actions, with the fix in the
message. Setup-only bootstraps (like the first dotfiles clone) run here and
then never bother you again. What's marked `canWait` (the big downloads, the
builds from source) comes last, once the machine is usable and every
question has been asked: walk away, or stop it and run `machine new`
again whenever, and it picks up what's left.

On a terminal, the steps run live. A finished step is one line (`✔ brave
1.100.59  8s`); the running one is a spinner, its name, where the run is
(`12/57`) and its output so far, which fills the screen but for the last
few finished steps. That's where a step's prompt shows (a login, a
passphrase), and what you type goes to it; Ctrl-C stops the run. A failed
step keeps its whole output on screen under its `✘` line, and every step's
whole output, the successful ones' too, goes to the run's log in
`~/.local/state/loadout/runs/`, which the run names when it ends.
`LOADOUT_PLAIN=1` prints each step's output as it comes instead, between a
line that starts it and one that ends it; so does any run without a
terminal (a pipe, cron).

## When the fleet needs a newer tool

Raising `minLoadoutVersion` in the repo is how you roll the fleet forward
deliberately — a repo that leans on a newer binary's built-in installers, or
on any newer manifest feature, declares the floor in the same commit. A
machine that pulls the new floor with an old binary refuses
*everything* with one instruction — `run: loadout self upgrade` — and that
command needs no repo, so it works even mid-refusal. A lock compiled by a
newer loadout than a machine runs is refused the same way.

`machine sync` doesn't stop there: it's the command that pulls the new floor, so
it upgrades loadout itself and carries on with the new version:

```console
$ loadout machine sync
 ↑  this config repo now needs loadout >= 1.1.0 (you have 1.0.0): upgrading
Installed /home/you/.local/bin/loadout (v1.1.0, was v1.0.0)
 ✔  loadout upgraded; syncing with it
 ✔  configs applied
 ✔  committed machines/state/t2-macbook.json
 ✔  pushed
```

If no release meets the floor yet (you raised it before tagging), `machine sync`
says so and installs nothing. This is also how a fleet moves to a new
major version of loadout: once the repo's manifests are written for it
(with `minLoadoutVersion: "2.0.0"`), each machine's next `machine sync` meets a
lock written by loadout 2 and upgrades itself. Machines that keep up
never see the refusal at all: the status footer and `machine outdated` had already
nagged them past it.

## The loop, compressed

```
declare (edit, compile, commit)  →  converge (machine new / install / run)
        ↑                                          ↓
    machine diff   ←   publish (machine sync)   ←   observe (machine status)  ←  upgrade (machine outdated → installer upgrade)
```

Bare `loadout` is that loop as a screen: observe on open, converge or
upgrade on enter, publish on `S`.

Every arrow is explicit, every state is inspectable, and every "is it
really?" has a check answering it. That's the whole idea: a machine is
never mysterious — it's just carrying its loadout, or visibly not.
