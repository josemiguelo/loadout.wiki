# loadout

Every machine you own carries a **loadout** — the set of programs it's
equipped with, the way each one gets installed, and the maintenance steps
that keep it healthy. On most machines that loadout is implicit: it lives in
shell history, in "oh right, I installed that from a tap", in the drift
between the laptop you set up carefully and the desktop you set up in a
hurry.

**loadout** (the tool) makes the loadout explicit. You declare it once, in a
git repo; every machine converges to its declared loadout, observes itself
continuously, and publishes what it actually has — so drift, in every
direction, is always one command away from visible.

## The three truths

Everything in loadout is one of three kinds of truth, and they never mix:

| Truth | Where it lives | Who writes it |
|---|---|---|
| **Declared intent** — what each machine's loadout *should* be | your TypeScript manifests, compiled into `loadout.lock.json` | you, deliberately, in commits |
| **Observed reality** — what each machine *actually* has | `machines/state/<machine>.json` | the tool, only for the machine it runs on |
| **Remote candidates** — what the outside world *offers* | nowhere (asked live) | `loadout machine outdated` asks; nothing is stored |

The engine that connects them is the **check**: a re-askable command that
proves a piece of the loadout is really there (`rpm -q kitty`, `chezmoi
verify`, `test -f ~/.ssh/config`). loadout never trusts "it ran once" —
convergence means *making the checks pass*, and observation means *asking
them again*. Where a check lives follows where the truth lives: a package
database, a binary's version output, or a script you write only when neither
knows.

## Why "loadouts", plural

One repo holds the loadouts of your whole fleet — and, if you like, its
dotfiles too, each tool's manifest beside its config, observed and applied
like everything else ([Repo layout](Repo-Layout)).
Machines of the same kind share small **profiles** (`omarchy`, `macos`),
and each real machine declares only what makes it different — down to one
line for a machine that's pure standard issue:

```ts
machine("new-macbook", { extends: [macos] });
```

Machines see each other only through the state files they commit — plain
git, no server, works offline. `loadout machine diff` lays the fleet side by side.

## Design stance

- **Explicit over implicit, everywhere.** No package-manager auto-detection,
  no fallbacks, no heuristics. Every mapping is written down; errors beat
  guesses; the error message carries the fix. The manifests are
  TypeScript, and every declaration is a typed reference that other files
  import (`ripgrep`), so a misspelled name is an error in your editor
  before it's one in `loadout repo compile`, and go to definition finds where
  anything is declared.
- **Mechanics ship with the tool; intent lives in your repo.** dnf, dnf-repo
  (a vendor rpm repository), dnf-copr, brew, brew-cask, flatpak, apt,
  pacman, omarchy and omarchy-aur are built in — how to install, how to
  check, how to ask what's newer. Your repo says *which programs* and *which machine gets them from
  where*. `loadout installer list` shows what a name means, and an installer
  of your own with the same name replaces one. Built in is not detected:
  nothing picks an installer for you.
- **Checks are the truth.** Success isn't an exit code — it's the check
  passing afterwards.
- **Converging installs; upgrading is its own verb.** `machine new`
  and `program install` add what's missing and never move a version that's already
  there. `loadout installer upgrade` moves versions — a whole mechanism at a time
  (`dnf`, `brew`…), never a single package, because partial upgrades are
  what package managers exist to avoid. Pins you own (a version in a
  tool's config file, a plugin clone) are the exception: those update one
  item at a time, through the update your outdated source declares.
- **Intent and observation never mix.** The tool never edits your authored
  files, except when a chezmoi command you run through `loadout chezmoi`
  wrote them (it carries the change into your tool folder); you never edit
  state or the lock.
- **The mechanism lives inside; the concern is the name.** Scripts are named
  for what they assert (`dotfiles-pull`, `setup-git`), not for the tool that
  does it.

## Commands

Every command is a noun and its verb, never a compound name:

```
loadout machine    new | status | outdated | sync | diff | explain
loadout repo       init | compile
loadout program    install | explain
loadout script     run | check | explain
loadout config     apply | explain
loadout installer  list | upgrade
loadout self       upgrade
```

Only `loadout chezmoi …` and `loadout bun …`, other tools' command lines
passed through, stand alone. A bare `loadout script` lists its verbs, and
`program explain marker` on a script says to run `script explain marker`.

## Pages

- **[Repo layout](Repo-Layout)** — `loadout.ts`, `loadout repo compile` and
  the lock, names and imports, where manifest files live (where a tool lands,
  or a folder per tool), paths relative to their folder, machines, profiles,
  `data`, configs (`$HOME` and `/`, `loadout chezmoi`) and child repos.
- **[Writing your manifest](Writing-Your-Manifest)** — start with a
  one-line loadout and grow it: installers, ways to install, scripts and
  their options, profiles.
- **[A day with loadout](A-Day-With-Loadout)** — the whole lifecycle in
  practice: observing, maintaining, adding gear, new-machine day.
- **[A real repo](https://github.com/josemiguelo/.dotfiles)** — the author's
  live fleet config and dotfiles; every pattern on these pages links into it.

## Install

```console
$ curl -fsSL https://raw.githubusercontent.com/josemiguelo/loadout/master/install.sh | sh
```

One binary for linux-x64, linux-arm64, macos-arm64 and macos-x64, with
nothing else to install. It's written in TypeScript and carries bun
inside, which makes it about 70 MB (90 MB on Linux, where it needs glibc:
musl distributions like Alpine can't run it). It shells out to your package managers
and `git`, so those must be on `PATH`. That bun runs your manifests and
scripts, so any machine can edit them: no Node, no npm. Already installed? `loadout
self upgrade`.

Then just run `loadout`: on a terminal the bare command is the **home
screen** — a sidebar with programs, scripts, configs (when the repo has
them), remote and fleet, each with its verdict, and the chosen one's list
beside it. Tick rows, press enter, and the command runs in a terminal
inside the screen. Everything it shows is a command you could have run
yourself; the [day page](A-Day-With-Loadout) walks it.
