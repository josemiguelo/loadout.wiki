# Writing your manifest

The manifest is where you declare loadouts. This page grows one from a few
lines to a full fleet config, one capability at a time. Every pattern links
to a live example in [josemiguelo/.dotfiles](https://github.com/josemiguelo/.dotfiles),
a real repo running two machines, dotfiles included. Where the files go is
[Repo layout](Repo-Layout)'s subject; this page is about what goes in them.

Manifests are TypeScript. Each declaration is a call that takes a name and
its settings (`program("ripgrep", { … })`) and returns a typed reference;
export it, and other files import it (`ripgrep`, `setupGit`). A typo in a
name is an error in [your editor](#8-your-editor-knows-your-manifest)
before you save, and `loadout repo compile` names the file, line and column of
any mistake it catches. You need no TypeScript beyond what's on this page:
objects, lists, consts, imports and calls.

## 1. The smallest possible loadout

A loadout needs three things: a program, an installer that says how to
install it, and a way to **prove it's there** (the installer's check, here).
`loadout repo init` writes a start of all three:

```ts
// installers/brew.loadout.ts — how Homebrew works, described below
import { installer } from "loadout";

export const brewInstaller = installer("brew", {
  neededBinary: "brew",
  installCommand: "HOMEBREW_NO_ASK=1 brew install {packageName}",
  checkCommand: "brew list --versions {packageName}",
  upgradeCommand: "brew upgrade",
});
```

```ts
// programs/cli.loadout.ts
import { program } from "loadout";
import { brewInstaller } from "../installers/brew.loadout.ts";

export const ripgrep = program("ripgrep", {
  description: "fast grep",
  installWith: [brewInstaller],
});
```

```ts
// machines/machines.loadout.ts — how THIS machine installs it
import { machine } from "loadout";
import { brewInstaller } from "../installers/brew.loadout.ts";
import type { Data } from "./data.ts";
import { ripgrep } from "../programs/cli.loadout.ts";

machine<Data>("laptop", {
  install: [brewInstaller(ripgrep)],
});
```

Then compile, and use it:

```console
$ loadout repo compile
 ✔  wrote loadout.lock.json
$ loadout machine status
```

That's a working repo: `loadout machine status` observes it, `loadout
machine new` converges it. A program's `installWith` lists the
installers it is *truthfully* available through — one way each — and the
machine says which one it uses, by calling that installer with it. Ask
what a name means before trusting it:

```console
$ loadout installer list brew
installer brew
  neededBinary    brew
  installCommand  HOMEBREW_NO_ASK=1 brew install {packageName}
  upgradeCommand  brew upgrade
  checkCommand    brew list --versions {packageName}
  versionRegex    /([0-9]+\.[0-9][0-9.]*)/
```

The check is not decoration — it *is* the definition of "installed". The
version in status is brew's truth, not the binary's self-report.

What a machine installs is also its **membership**: a program it doesn't
install simply isn't part of its loadout. One manifest serves machines with
different subsets — no conditionals, no OS detection, just a line in the
machine.

## 2. Installers: how a package manager works

An **installer** is how to install, how to check, and how to ask what's
newer, defined once with `{packageName}` standing for the package id.
**loadout ships none**: you declare the ones your machines use, and nothing
about them is hidden. `loadout repo init` writes two to start from, brew and
apt. This is the brew one:

```ts
import { installer } from "loadout";

// Homebrew, on macOS and Linux.
export const brewInstaller = installer("brew", {
  // The command that must exist before anything can be installed this way.
  neededBinary: "brew",

  // Installs one package. HOMEBREW_NO_ASK keeps brew from stopping to ask.
  installCommand: "HOMEBREW_NO_ASK=1 brew install {packageName}",

  // Prints the installed version, and fails when the package isn't installed.
  checkCommand: "brew list --versions {packageName}",

  // Finds the version in what the commands print: the part in ( ) is kept.
  // This is also the default, the first dotted number, so you can leave it out.
  versionRegex: /([0-9]+\.[0-9][0-9.]*)/,

  // Lists every outdated package, one "<package> <newer version>" line each.
  // awk turns brew's "<package> (<old>) < <new>" lines into that, dropping a
  // tap's prefix from the name.
  listOutdatedCommand:
    `HOMEBREW_NO_AUTO_UPDATE=1 brew outdated --verbose | awk '{name=$1; sub(/.*\\//, "", name); version=$NF; gsub(/[()]/, "", version); print name, version}'`,

  // Upgrades everything installed this way, never a single package.
  // Installers with the same upgradeCommand upgrade once.
  upgradeCommand: "brew upgrade",
});
```

Every setting is optional:

| Setting | What it says |
|---|---|
| `neededBinary` | the command that must exist before installing this way |
| `installCommand` | installs `{packageName}` |
| `checkCommand` | prints the installed version; fails when it isn't installed |
| `versionRegex` | finds the version, as its first group; the first dotted number when unset |
| `listOutdatedCommand` | lists every outdated package, one `<package> <newer version>` line each |
| `newerVersionCommand` | one package's newer version, for a tool that can't list them all |
| `upgradeCommand` | upgrades everything installed this way |
| `needsSudo` | its commands run sudo from inside without saying `sudo` |
| `installerParams` | [values each program gives](#installers-that-need-a-value-per-program) |
| `keepUnused` | why it stays although nothing uses it |

Export each one and import it where it's used, like any declaration. In a
program it's listed as it is (`installWith: [brewInstaller]`) or called with
what that program's package needs (`brewInstaller({ packageName: "gh" })`);
in a machine it's called with the programs it installs
(`brewInstaller(just, vim)`). The CLI and the lock use its name, `brew`.

`upgradeCommand` has no package in it: `loadout installer upgrade brew` moves
everything brew manages, and there is no way to ask for one package (see
[the day page](A-Day-With-Loadout#acting-on-it) for why). Installers with the
same command run it once. An installer without one still installs and checks;
its rows just can't be selected for upgrading.

An installer's commands run in its file's folder, so a helper script can sit
beside it, in `.loadout/`. Mechanisms of one tool (formulae and casks, say)
are a function that returns `installer(…)` with what differs. The live repo
declares brew, Omarchy and Flatpak installers that way
([.dotfiles](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts));
the examples below use them, by name.

```sh
loadout installer list          # the installers this repo declares
loadout installer list brew     # the exact commands that will run
```

Your repo says *which programs* you want and *where each machine gets
them*. Nothing is detected: loadout never picks an installer for you — the
machine does, always.

### What must come first: `needs`

Some things must be in place before anything an installer installs:
Homebrew itself before any brew package, pacman's package lists before any
Omarchy install, the Flathub remote before any flatpak. Say it once, on
the installer, and every program installed through it waits for it:

```ts
brewInstaller.needs(setupBrew);
omarchyInstaller.needs(omarchyPackageLists);
flatpakInstaller.needs(flathubRemote);
```

It's said apart from the installer so that the installer's file imports no
program, which would make an import cycle. The needed program
must be installed on the machine like any other (a machine that installs
through brew installs `setup-brew` too), and it's exempt from its own
installer's rule: `flathub-remote` is itself installed with `flatpakInstaller`.
Programs with nothing between them install in name order, so anything that
must come first says so.

### When what comes first is the tool itself: `addsToPath`

Before anything runs, loadout checks that every installer the plan uses
has its tool (its `neededBinary`) on the machine. When the tool is one of
your programs, say so on the way it's installed, and a plan that installs
it first may install through it too:

```ts
// loadouts/private_dot_local/share/.flatpak.loadout.ts
import { program } from "loadout";
import { flatpakInstaller } from "../../.installers/flatpak.loadout.ts";
import { omarchyInstaller } from "../../.installers/omarchy.loadout.ts";

export const flatpakProgram = program("flatpak", {
  description: "flatpak app runtime",
  installWith: [
    // So a plan installing it may install flatpaks after it.
    omarchyInstaller({ addsToPath: { flatpak: true } }),
  ],
});

export const flathubRemote = program("flathub-remote", {
  description: "flathub flatpak remote (user)",
  installWith: [
    // A remote, not an app: its neededBinary comes from flatpak, the rest is its own.
    flatpakInstaller({
      installCommand: "flatpak --user remote-add --if-not-exists flathub …",
      isInstalled: "x=$(flatpak --user remotes --columns=name) && printf '%s\\n' \"$x\" | grep -qx flathub",
    }),
  ],
});

flatpakInstaller.needs(flatpakProgram, flathubRemote);
```

```console
$ loadout program install stremio --dry-run
Plan for t2-macbook-omarchy:
  + flatpak         [omarchy] omarchy pkg add flatpak
  + flathub-remote  [flatpak] flatpak --user remote-add --if-not-exists flathub …
  + stremio         [flatpak] flatpak --user install -y flathub com.stremio.Stremio
```

The program must install before everything that goes through its tool
(`needs` or `dependsOn`); if it would come after, the plan is refused
and says so.

`true` means the binary is already on PATH once it's installed. When the
tool lands somewhere a fresh shell doesn't look, give the folder instead.
Homebrew is the usual one: until your shell runs `brew shellenv`, `brew`
isn't on PATH.

```ts
export const setupBrew = program("setup-brew", {
  description: "Homebrew installed and owned by the login user",
  installWith: [
    custom("linux", {
      module: () => import("./.loadout/setup-brew.ts"),
      needsSudo: true,
      addsToPath: { brew: "/home/linuxbrew/.linuxbrew/bin" },
    }),
    custom("macos", {
      installCommand: "…Homebrew's installer…",
      needsSudo: true,
      addsToPath: { brew: "/opt/homebrew/bin" },
    }),
  ],
});

brewInstaller.needs(setupBrew);
```

Every command that goes through `brew` (installs, checks, `machine outdated`,
`upgrade`) then runs with that folder first on PATH, on the machines that
install `setup-brew` that way, so the brew installers work on a
fresh machine:

```console
$ loadout program install ripgrep --dry-run
Plan for t2-macbook-omarchy:
  = setup-brew  installed
  + ripgrep     [brew] PATH="/home/linuxbrew/.linuxbrew/bin:$PATH"; export PATH; HOMEBREW_NO_ASK=1 brew install ripgrep
```

Live: [.flatpak.loadout.ts](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_local/share/.flatpak.loadout.ts),
[.homebrew/](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts/private_dot_config/.homebrew).

### Commands that ask for sudo, or anything else

Every command runs in your terminal, from the home screen too, so sudo
prompts and other questions reach you as in a shell.

A run asks for your sudo password once, before its first step, when one of
its steps needs it: a command that says `sudo` (`sudo dnf install -y
{packageName}`), or one that declares `needsSudo: true` because it calls
sudo from inside (`omarchy pkg add`, Homebrew's installer, your own
script). After that, every step finds sudo ready, so a long
`machine new` doesn't stop halfway for the password:

```ts
export const setupLibvirt = script("setup-libvirt", {
  description: "libvirtd enabled and the login user in its group",
  module: () => import("./.loadout/setup-libvirt.ts"),  // runs sudo systemctl and usermod
  needsSudo: true,
  runAfter: [libvirt],
});
```

`needsSudo: true` goes on a script, a way to install (it replaces its
installer's), an installer or an outdated source, as the live repo's
Omarchy installers do. A step that needs
sudo without saying so still works: it just asks in the middle of the run,
when sudo wants the password again.

### Installers that need a value per program

Some installers need more than a package id — a COPR name, a vendor's
repository. A program passes it by calling the installer with it, beside
any other setting:

```ts
export const kitty = program("kitty", {
  description: "kitty terminal emulator",
  installWith: [dnfCoprInstaller({ copr: "solopasha/kitty" }), omarchyInstaller, brewCaskInstaller],
});

export const code = program("code", {
  description: "Visual Studio Code",
  installWith: [
    // a file beside this one; or the vendor's URL
    dnfRepoInstaller({ repofile: repoFile(".loadout/vscode.repo") }),
    omarchyInstaller({ packageName: "visual-studio-code-bin" }),
  ],
});
```

`repoFile(…)` is a path next to the file that declares it, checked like
any other path. An installer that needs a value is always called with
it: your editor marks a bare `dnfCoprInstaller`. Your own
installer declares `installerParams: ["tap"]` and uses `{tap}` in its
commands like `{packageName}`, and programs pass it the same way. You
name the export; here it's `brewTap`:

```ts
// loadouts/private_dot_config/.homebrew/.homebrew.loadout.ts
export const brewTap = installer("brew-tap", {
  installerParams: ["tap"],
  neededBinary: "brew",
  installCommand: runFile(".loadout/brew-taps.ts", "install", "{tap}", "{tap}/{packageName}"),
  checkCommand: "brew list --versions {packageName}",
});
```

```ts
// loadouts/private_dot_config/.terraform.loadout.ts
import { program } from "loadout";
import { brewTap } from "./.homebrew/.homebrew.loadout.ts";

export const terraform = program("terraform", {
  description: "HashiCorp Terraform",
  installWith: [brewTap({ tap: "hashicorp/tap" })],
});
```

A declared param nobody supplies — or one the installer never declared —
is an error, so a half-filled command can't reach a shell. This is what a
family of near-identical install scripts collapses into: a vendor's
`.repo` file beside its app, or a tap, is data, not code. The live repo's
taps went this way
([.homebrew/](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts/private_dot_config/.homebrew)).

## 3. When a program deviates: its ways to install

A program lists the ways it can be installed, in order: installers as
they are (`installWith: [omarchyInstaller]`), an installer called with
settings for one that deviates right where it's named, and
`custom(…)` for a way of its own. Every setting is optional and
falls back to the installer, so you override exactly what deviates:

```ts
export const stremio = program("stremio", {
  description: "Stremio media center",
  // package id ≠ program name; the rest derives
  installWith: [flatpakInstaller({ packageName: "com.stremio.Stremio" })],
});

// A virtual provide: its own check, the rest derives.
export const zlibDevel = program("zlib-devel", {
  installWith: [dnfInstaller({ versionCommand: "rpm -q --whatprovides zlib-devel" })],
});

export const firefox = program("firefox", {
  description: "Firefox browser",
  installWith: [
    // Its own install command; the check derives.
    dnfInstaller({ installCommand: runFile(".loadout/install-firefox.ts"), needsSudo: true }),
  ],
});
```

Naming an installer twice in one program (as it is and called with
settings, say) is an error.

A program installed without any package manager gets a way of its own:

```ts
export const ngrok = program("ngrok", {
  description: "ngrok tunnel",
  installWith: [custom({ module: () => import("./.loadout/install-ngrok.ts"), versionCommand: "ngrok version" })],
  searchPath: ["$HOME/.local/bin"],  // where it lands, before a shell has it on PATH
});
```

A program with several of its own gives each a name, and machines pick one
by calling the program with it: `custom("linux", { … })` and
`custom("macos", { … })`, installed as `setupBrew("linux")`. A
name the program doesn't have is an error in your editor and in compile.

Commands are strings, handed to `sh` as written: a shell's `$HOME`,
`${VAR}` or `$1` works in plain quotes. Inside backticks `${…}` is
TypeScript's, which is how a const lands in a command
(`` `git -C ${dotfilesCheckout} pull` ``); a shell's own is `\${VAR}`
there. Anything longer than a line reads better as a repo file:
`runFile(".loadout/x.sh", "a", "b")` is the command that runs it, each
argument exactly one word.

### Checks

Every way's check comes from its installer unless you say otherwise:

- `versionCommand: "cmd"` — the check prints a version (the first
  dotted number, or give a `versionRegex`).
- `isInstalled: "cmd"` — the check only says yes or no: exit 0 is
  installed, and no version is shown. For setup steps that are programs,
  like a package manager's config or a flatpak remote.
- `module: () => import("./.loadout/x.ts")` — a TypeScript module of
  yours: its `install()` installs it and its `check()` says whether it's
  there (yes/no; add a `versionRegex` when what its check prints holds a
  version). With a `versionCommand` beside it, that's the check, and the
  module only exports `install()` (ngrok, above).
- `versionRegex: /([0-9]+)/` — keep the installer's check, read its output
  differently (Sublime Text's build numbers). It's a real RegExp, without
  flags, and the version is its first group.

A way takes `versionCommand` or `isInstalled`, not both; `module` or
`isInstalled`; and `installCommand` or `module`: compile says which two
you gave. A program-level `versionCommand` (and `versionRegex`) checks
every way that has no check of its own.

```console
$ loadout script explain setup-brew
program setup-brew  — Homebrew installed and owned by the login user
  versionCommand        (none — status will always be 'unknown')
  installCommand.linux  module:.loadout/setup-brew.ts install   <- t2-macbook-omarchy
  checkCommand.linux    module:.loadout/setup-brew.ts check  (yes/no)
  needsSudo.linux       yes — a run that installs it asks for the password first
  dependsOn.linux       curl, git, gcc, procps-ng
  addsToPath.linux      brew (in /home/linuxbrew/.linuxbrew/bin)
  …
```

The blueprint list, most-common first — match top-down, first fit wins:

| Your case | Write | Live example |
|---|---|---|
| standard package | `installWith: [brewInstaller, omarchyInstaller]` | [ripgrep](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.ripgrep.loadout.ts) |
| different package id | `flatpakInstaller({ packageName: "app.id" })` | [stremio](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.stremio.loadout.ts) |
| special command, same installer | `flatpakInstaller({ installCommand: … })` | [flathub-remote](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_local/share/.flatpak.loadout.ts) |
| vendor rpm repository | `dnfRepoInstaller({ repofile: … })` | — |
| a COPR | `dnfCoprInstaller({ copr: … })` | — |
| a third-party Homebrew tap | an installer with `installerParams` | [terraform](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.terraform.loadout.ts) |
| needs a prior step | separate program + `dependsOn: […]` | [workmux](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/workmux/.workmux.loadout.ts) |
| every program of an installer needs it | `omarchyInstaller.needs(…)` | [omarchy-package-lists](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.omarchy/.omarchy-package-lists.loadout.ts) |
| a program installs an installer's tool | `addsToPath: { tool: true }` in its way (a folder when it's off PATH) | [flatpak](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_local/share/.flatpak.loadout.ts), [setup-brew](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.homebrew/.homebrew.loadout.ts) |
| install is a repo file, lands in a package manager | that installer called with `module` or `installCommand: runFile(…)` | [t2-arch-packages-repo](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/.etc/t2/.t2.loadout.ts) |
| truth isn't in a package database | `isInstalled: …` or a `module` | [omarchy-package-lists](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.omarchy/.omarchy-package-lists.loadout.ts), [intentional](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.intentional/.intentional.loadout.ts) |
| no package manager at all | `custom({ … })` + `versionCommand` | [ngrok](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/private_ngrok/.ngrok.loadout.ts) |

Longer install logic goes in a repo file, named by a `module` or a
`runFile(…)` — its existence is checked when you compile and on **every
load**, on every machine, so a typo fails immediately instead of on the
one fresh machine that needed it.

### Custom outdated sources

`loadout machine outdated` asks the installers — and anything else you declare. An
outdated source answers with the things that are behind, one row each:
an item, its current version, the candidate, and an optional note. The
rows join the table tagged with the source's name, and the note renders as
a dim annotation (`21 commit(s) behind`). A row's link becomes something
you can open: the home screen marks it `↗` and `K` opens it in your
browser — the live sources link the GitHub compare page for the two shas,
so `K` on a plugin row shows exactly the commits you don't have yet, the
way `K` does in lazy.nvim.

A source usually belongs to a script — the script keeps the clones
present, its source says which are behind — so it's declared right there,
named after the script:

```ts
// loadouts/private_dot_config/tmux/.tmux.loadout.ts — beside tmux.conf
export const tmuxPlugins = script("tmux-plugins", {
  description: "tmux plugins tmux.conf declares",
  module: () => import("./.loadout/plugins.ts"),
  runAfter: [tmux, tpack],
  updates: () => import("./.loadout/outdated-plugins.ts"),
});
```

`updates` names a module that exports two functions: `listOutdated()`
returns what's behind, as `OutdatedItem`s (`item`, `current`,
`candidate`, and an optional `note` and `link`), and `update(item)` moves
one of them:

```ts
// .loadout/outdated-antidote.ts
import { clonesBehind, fastForward } from "loadout/script";
import { ANTIDOTE } from "#antidote";

const antidote = { name: "antidote", dir: ANTIDOTE };

export const listOutdated = () => clonesBehind([antidote]);
export const update = () => fastForward(antidote);
```

A `listOutdated()` that throws shows as the source having failed, never
as nothing outdated. A script with two sources names each:

```ts
export const zshPlugins = script("zsh-plugins", {
  description: "antidote and the bundles .zplugins declares",
  module: () => import("./.loadout/plugins.ts"),
  runAfter: [zsh],
  updates: {
    antidote: () => import("./.loadout/outdated-antidote.ts"),
    "antidote-plugins": () => import("./.loadout/outdated-antidote-plugins.ts"),
  },
});
```

A source in another language spells its commands out in the script's
`outdated` list: `command` prints an `<item> <current> <candidate>
[note…]` line per outdated thing (a URL at the end of the note is the
row's link), and `upgradeCommand` updates one, `{item}` being the row's
name:

```ts
outdated: [
  {
    name: "pins",
    command: runFile(".loadout/outdated-pins.sh"),
    upgradeCommand: runFile(".loadout/outdated-pins.sh", "update", "{item}"),
  },
],
```

A source that belongs to nothing is a call of its own,
`outdated("name", { command: "…" })`.

The update is what makes a source's rows *actionable*: loadout runs it
**once per item you pick** — the opposite of an installer's sweep, because
a pin in a file or a plugin clone is independent of its neighbours and one
failure shouldn't take the rest down. A command source without
`upgradeCommand` stays read-only (`[–]` on the home screen) — the source
reports, and the fix stays yours. `loadout installer upgrade --item
<source>/<name>` runs the same update from the command line. When another
tool owns the thing, hand the update to that tool rather than writing its
files behind its back: the live repo's
[nvim-plugins](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/nvim/.nvim.loadout.ts)
asks lazy.nvim to move one plugin, so Lazy remains the only writer of
`lazy-lock.json`. Unlike the listing, whose answer is what loadout reads,
the update is judged by whether it throws (or, for a command, its exit
code) alone — print what you like.

Sources are **questions about the outside world**, not part of any
machine's loadout: no machine opts into them, no check observes them, no
state records them. Their answers appear only in `machine outdated`, never in
`machine status`. One rule governs what a source answers: **only outdated items
speak** — current, offline, or not-set-up-here all mean an empty list.

The live repo runs a whole family of them, one per pinned surface of the
dotfiles — each is a worked example of a pattern you can copy:

| Question | Pattern | `update(item)` | Live example |
|---|---|---|---|
| version pins vs upstream releases | list the tool's versions, keep the pin's **major**, newest of those (`mise latest` alone jumps majors) | install it, rewrite the pin | [mise-tools](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/mise/.loadout/outdated-tools.ts) |
| local clones vs their remotes | `clonesBehind()`: fetch each clone, commits behind in the note | `fastForward()` that clone, or the owning tool's own update | [tmux-plugins](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/tmux/.loadout/outdated-plugins.ts) · [antidote](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/zsh/.loadout/outdated-antidote.ts) · [antidote-plugins](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/zsh/.loadout/outdated-antidote-plugins.ts) · [omarchy-plugins](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.omarchy/.loadout/outdated-plugins.ts) |
| pins another tool owns | ask that tool (headless nvim → lazy.nvim's own check) | ask it to update that one plugin, so it keeps writing its own lockfile | [nvim-plugins](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/nvim/.loadout/outdated-plugins.ts) (both through a helper shared with `plugins.ts`) |
| a binary no package manager knows | the vendor's "latest" endpoint vs `--version` | the binary's own updater | [claude](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_claude/.loadout/outdated-claude.ts) |

Every one is a module of two functions — one file per concern, so the
question and its answer can't drift apart. The last row is the pattern for
any program installed by its own command: no installer asks for it, so
the program itself says how —

```ts
export const claude = program("claude", {
  description: "Claude Code CLI",
  installWith: [custom({ installCommand: "curl -fsSL https://claude.ai/install.sh | bash" })],
  searchPath: ["$HOME/.local/bin"],
  versionCommand: "claude --version",
  updates: () => import("./.loadout/outdated-claude.ts"),
});
```

— on a program, the module exports `newerVersion()`, the newest version
when this one is behind (`undefined` otherwise), and `update()`, which
updates that program alone, run as `loadout installer upgrade <program>`. A program
in another language says it with `newerVersionCommand` and `upgradeCommand`.
The clone-walking sources are thin wrappers over `clonesBehind()` and
`fastForward()` from `"loadout/script"`: fetch every clone in parallel,
report a row only when it is behind its remote tip, annotate with the
commits-behind count when history can answer, and fast-forward exactly the
clone named on update. (omarchy-plugins updates through `omarchy plugin
update` instead, which also validates the plugin and reloads the shell.)

In every case the pinned shas and versions are *intent*, so upstream
movement is a candidate, not drift — which is exactly the `outdated`/`machine status`
boundary.

## 4. Scripts: the non-package half of a loadout

A loadout isn't only packages. Dotfiles, service enablement, installing
mise's pinned versions — anything with nothing to "have" is a script, and
the rule is the same: **it must carry a check**, because the check is the
only way to observe it.

```ts
// loadouts/private_dot_config/chezmoi/.chezmoi.loadout.ts — paths relative to it
export const dotfilesPull = script("dotfiles-pull", {
  description: "pull dotfiles source when behind its origin",
  module: () => import("./.loadout/pull.ts"),
  notDuringSetup: true,
});

export const dotfilesPush = script("dotfiles-push", {
  description: "push dotfiles source when ahead of its origin",
  module: () => import("./.loadout/push.ts"),
  runAfter: [dotfilesPull],
  notDuringSetup: true,
});
```

- **What it runs**: a `module`, or `runCommand` with a `checkCommand`.
  A module is a TypeScript file of yours that exports `check()` (is it
  done?) and `install()` (do it):

  ```ts
  // .loadout/marker.ts: done when its marker says "ready".
  import { env, read } from "loadout/script";

  const marker = `${env.fragmentDir}/marker.txt`;

  export async function check() {
    return (await read(marker)).trim() === "ready";
  }

  export async function install() {
    await Bun.write(marker, "ready\n");
  }
  ```

  A check returns `true` when it's done; one that throws isn't, and its
  message says why, as does whatever it prints (`missing: dotfiles source
  is 2 commit(s) behind origin` in `machine status`). An install that throws fails
  with its message. Compile never runs a module: it only notes which file
  the `import()` names, so keep it a plain relative path. A module that a
  systemd unit or a hook also runs keeps those modes under `if
  (import.meta.main)`
  ([omarchy-theme.ts](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/tmux/.loadout/omarchy-theme.ts)).

  For a few commands, `runCommand` and `checkCommand` say them inline.
  Both take a list too, which must all pass in order:

  ```ts
  export const dotfilesCheckout = "$HOME/Repos/gh/josemiguelo/dotfiles/all_worktrees/master";
  export const dotfilesHttps = "https://github.com/josemiguelo/.dotfiles.git";
  export const dotfilesSsh = "git@github.com:josemiguelo/.dotfiles.git";

  export const dotfilesSshRemote = script("dotfiles-ssh-remote", {
    description: "point the chezmoi checkout's pushes at the ssh dotfiles remote",
    runCommand: [
      `git -C ${dotfilesCheckout} remote set-url origin ${dotfilesHttps}`,
      `git -C ${dotfilesCheckout} config remote.origin.pushurl ${dotfilesSsh}`,
    ],
    checkCommand: [
      `test "$(git -C ${dotfilesCheckout} config --get remote.origin.url)" = ${dotfilesHttps}`,
      `test "$(git -C ${dotfilesCheckout} config --get remote.origin.pushurl)" = ${dotfilesSsh}`,
    ],
  });
  ```
- **Any language**: a script file in another language is a command,
  `runFile()`, and its check another:

  ```ts
  export const setupThing = script("setup-thing", {
    runCommand: runFile(".loadout/setup.sh"),
    checkCommand: runFile(".loadout/setup.sh", "check"),
  });
  ```

  The file runs with the interpreter its first line names, like any
  executable, and with `sh` when it has none; it doesn't need to be
  executable. Each argument is exactly one word.

  loadout is a bun: it's built with one, and every command it runs
  (modules, scripts, checks, installs) finds loadout first on PATH as
  `bun`, so TypeScript works from the very first step of a new machine,
  before anything is installed. `loadout bun --version` says which bun
  that is, and `loadout bun …` runs it. A newer bun comes with a newer
  loadout (`loadout self upgrade`). It's loadout's own: your shells keep
  whatever bun you install (mise, brew), at whatever version.

  Files you run yourself can use it too, such as your own commands.
  `loadout bun <file>` runs a TypeScript file in a few milliseconds, with
  `"loadout/script"` and your repo's `package.json` imports. Unlike bun, it
  ignores the `bunfig.toml` and `.env` of the folder you run it from, so a
  command behaves the same in any project. The easy way
  to put such files in your PATH is the repo's
  [commands](Repo-Layout#commands-typescript-files-in-your-path):

  ```ts
  dotfiles: {
    tools: "loadouts/*",
    home: ".chezmoi-home",
    commands: { files: "loadouts/*/.loadout/bin/*.ts", into: ".local/bin" },
  },
  ```

  For a file outside them, these two lines make it run that way, even from
  a terminal, tmux or window manager whose PATH lacks `~/.local/bin`:

  ```ts
  #!/bin/sh
  // 2>/dev/null; exec "$HOME/.local/bin/loadout" bun "$0" "$@"
  import { isOnPath } from "loadout/script";
  ```

  `sh` runs the second line, and TypeScript reads it as a comment.

  A script in TypeScript gets loadout's side of the deal from
  `"loadout/script"` (inside loadout like the manifests' SDK, and typed by
  the same `node_modules/@types/loadout`): `env` for what loadout sets,
  `OutdatedItem`, `clonesBehind()` and `fastForward()` for outdated
  sources, `runStep(step)` for a file a command runs, and Bun Shell
  helpers like `outputOf`, `succeeds`, `isOnPath`, `read` and
  `sudoWrite`. A script that writes its own path into a hook or a wrapper
  takes it from `mainCheckoutPath(import.meta.path)`: the copy in the
  repo's main checkout (a clone's own folder, or in a bare repo the
  worktree of its default branch), so a hook installed while you try a
  feature in a worktree keeps working once that worktree is gone.
  `runStep()` calls the step with the command's arguments; a failure
  exits 1 with one line saying why:

  ```ts
  #!/usr/bin/env bun
  // .loadout/brew-taps.ts: runFile(".loadout/brew-taps.ts", "install", "{tap}", "{tap}/{packageName}")
  import { runStep } from "loadout/script";

  async function install(tap: string, name?: string, kind?: string) {
    // … tap it, trust it, install name from it
  }

  await runStep((_install, tap, name, kind) => install(tap, name, kind));
  ```

  None of it is required: a `runFile()` script is still any executable.

  Any other interpreter is a program you install, so it's there before
  any script runs. Scripts get every folder a program adds to PATH first
  on PATH, so one that lands where a fresh shell doesn't look yet is still
  found (brew's formulas already are, through setup-brew's `addsToPath`).
  For one of your own, say where:

  ```ts
  export const uv = program("uv", {
    installWith: [
      custom({
        installCommand: "curl -LsSf https://astral.sh/uv/install.sh | sh",
        addsToPath: { uv: "$HOME/.local/bin" },
      }),
    ],
  });
  ```
- **`runAfter: […]`** orders it after programs or other scripts
  (`tmux`, `dotfilesPull`); it never pulls them in. Every
  program installs before any script runs.
- **Modes** scope where it runs: `setupOnly: true` for one-time bootstraps
  that should never clutter the home screen's scripts list,
  `notDuringSetup: true` for recurring upkeep that `machine new`
  shouldn't run, neither for both. `machine status` observes everything a machine runs
  regardless. A slow script setup can leave for last says so with
  `canWait` (see [What can wait](#7-growing-without-losing-the-plot)).
- A script runs in its own file's folder, with `LOADOUT_REPO`,
  `LOADOUT_FRAGMENT_DIR`, `LOADOUT_MACHINE` and `LOADOUT_OS` set (`env`
  in TypeScript), so it reads its siblings by name and a shared helper by
  `"$LOADOUT_REPO/lib/…"`.
- Split concerns by their truth. The live dotfiles checkout's git side is
  two scripts —
  [pull](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/chezmoi/.loadout/pull.ts)
  (am I behind the remote? — throttled fetch, offline-safe) and
  [push](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/chezmoi/.loadout/push.ts)
  (does the remote lack anything from here?) — because those are two
  different questions with two different converges. Whether the files
  match is loadout's own question: [configs](Repo-Layout#configs).
  [mise-tools](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/mise/.loadout/tools.ts)
  answers one more: is every version mise's config pins installed? A pin
  moved on another machine arrives here as one missing version, installed
  by one script. Every git-clone family follows the same rule — the disk
  must match its own configuration file:
  [nvim-plugins](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/nvim/.loadout/plugins.ts)
  (every plugin the spec enables, at its `lazy-lock.json` commit — asked of
  Lazy itself, since a `cond = false` plugin stays in the lock but is never
  cloned),
  [tmux-plugins](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/tmux/.loadout/plugins.ts)
  and
  [zsh-plugins](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/zsh/.loadout/plugins.ts)
  (no lockfile there, so presence: every declared plugin or bundle has a
  clone). Whether a clone is *behind its remote* is a different question,
  and stays with the outdated sources.

## 5. Options

A machine can call a script with options: `t2ChargeLimit({ limit: 90 })`
in its `run` list. The module's `check` and `install` both get them, so
one script serves machines that differ only in a value. A script that
takes options names its **rules** beside its module:

```ts
// loadouts/.etc/t2/.t2.loadout.ts
export const t2ChargeLimit = script("t2-charge-limit", {
  description: "battery charge limit in the T2 SMC (T2 Mac)",
  module: () => import("./.loadout/charge-limit.ts"),
  rules: () => import("./.loadout/charge-limit.rules.ts"),
  needsSudo: true,
});
```

The rules file exports the `Options` type and `validate(options)`, which
returns what's wrong, or nothing (`false` or `undefined`) when they're
right:

```ts
// loadouts/.etc/t2/.loadout/charge-limit.rules.ts
export type Options = {
  /** A whole percentage from 1 to 100; the SMC stops 5 points below it. */
  limit: number;
};

export const validate = ({ limit }: Options) =>
  (!Number.isInteger(limit) || limit < 1 || limit > 100) && `the limit is a whole percentage from 1 to 100, not ${limit}`;
```

```ts
// loadouts/.etc/t2/.loadout/charge-limit.ts
import type { Options } from "./charge-limit.rules.ts";

export async function check(options: Options) { … }
export async function install(options: Options) { … }
```

Your editor checks every call against `Options` as you type. Compile runs
`validate` on every call, and stops at the call's file and line:

```console
$ loadout repo compile
error: machines/profiles/t2-macbook.profile.loadout.ts:57,5: script 't2-charge-limit': the limit is a whole percentage from 1 to 100, not 120
```

loadout runs `validate` again before `check` and `install`, so the module
never calls it. Compile does run the rules file, so nothing else goes in
it: the type and `validate`, no imports of the module or work of its own.
Options are plain values — strings, numbers, booleans, lists and objects
of them — and their type can say anything TypeScript can: the live bar
widgets' rules let a widget sit `before`, `after` or `at` a place, exactly
one of them, so the call reads as the bar does:

```ts
omarchyBarWidgets({
  widgets: [
    { id: "josemiguelo.workspace-layout", section: "left", after: "evindor.keystroke" },
    { id: "io.github.sumdahl.media", section: "right", after: "omarchy.tray" },
  ],
}),
```

([.omarchy-shell.loadout.ts](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.omarchy/.omarchy-shell.loadout.ts)).
A script whose options are optional (`validate(options?: Options)`) may
also be listed bare, and gets none. Options only reach module scripts: a
`runCommand` script takes none, and compile says so.

To ask a script without running it, `loadout script check` runs its check
alone, with this machine's options. To try another value, change the call,
compile and ask again; the rules apply there too:

```console
$ loadout repo compile && loadout script check t2-charge-limit
 ✘  t2-charge-limit  not done
```

## 6. Machines and profiles: loadouts shared per kind

A machine says what it installs and what it runs. Machines of the same
kind mostly carry the same loadout, so the shared part lives in
**profiles**, and a machine extends a list of them, keeping only its
differences:

```ts
// machines/profiles/shared.loadout.ts
import { atuin } from "../../loadouts/private_dot_config/atuin/.atuin.loadout.ts";
// … one import per tool

// The shell tools every Omarchy and macOS machine has.
export const everydayCli = [yazi, fzf, starship, atuin, bat, eza, btop, fd, gitDelta, gum, lazydocker, lazygit, ripgrep, treeSitterCli, zoxide];
```

```ts
// machines/profiles/omarchy.profile.loadout.ts
import { profile } from "loadout";
import { brewInstaller } from "../../loadouts/.installers/brew.loadout.ts";
import { omarchyInstaller } from "../../loadouts/.installers/omarchy.loadout.ts";
import type { Data } from "../data.ts";
import { everydayCli } from "./shared.loadout.ts";
// … and the tools it names

export const omarchyProfile = profile<Data>("omarchy", {
  data: { omarchy: true },
  install: [
    omarchyInstaller(zsh, tmux, kitty, everydayCli),
    brewInstaller(just, vim),
    setupBrew("linux"),
    tpack("linux"),
    // only one way each: nothing to choose
    ngrok,
    intentional,
  ],
  run: [zshPlugins, defaultShell, tmuxPlugins, omarchyIdle({ lockSeconds: 1000 })],
});
```

```ts
// machines/profiles/t2-macbook.profile.loadout.ts
export const t2Macbook = profile<Data>("t2-macbook", {
  extends: [omarchyProfile],
  install: [omarchyInstaller(solaar)],
  run: [
    sshKey("id_ed25519"),
    t2KeySwaps,
    t2ChargeLimit({ limit: 90 }),
  ],
});
```

```ts
// machines/t2-macbook-omarchy.loadout.ts
machine<Data>("t2-macbook-omarchy", {
  extends: [t2Macbook],
});
```

- **`omarchyInstaller(programs…)`** in `install` installs each of those
  programs through that installer. A program with only one way needs
  no installer — `ngrok` alone — and one with several, named on its own,
  is a compile error that lists them. One of its own named ways is the
  program called with the name: `setupBrew("linux")`.
- **`run: [x]`**, with **`x({ … })`** as an entry for a script that takes
  options, opts a machine into scripts. Only those run and are observed
  on it.
- **Shared lists** are plain consts (`everydayCli`), exported and imported
  like anything else: one line adds a tool to every profile using the
  list, and each profile still says which installer it comes through.
  Lists inside lists flatten, so a const sits in `install`, `run` or an
  installer's call beside plain entries. The same goes for a small
  function that saves repeating two scripts called with one value:

  ```ts
  // loadouts/.ssh/.ssh.loadout.ts
  export const sshKey = (name: string) => [setupSsh({ key: name }), githubSshKey({ key: name })];
  ```

  — a machine then runs `sshKey("id_ed25519")`. A long list can live
  beside the scripts it configures: the live repo's Omarchy profile just
  runs `omarchyBarFn()`, a function declared next to the bar's scripts.
  That's the convention: consts and functions for lists and options,
  and every program, script and machine written out by its own call, so
  you find any of them by name.
- The machine wins over its profiles: per program, scripts by name (with
  the options it calls them with), `data` table by table. Two profiles of
  one `extends` list setting the same thing differently is an error, so
  their order never changes the result. Profiles may extend profiles;
  machines extend profiles only. There is deliberately **no
  subtraction**: a profile's entry is a promise every machine extending it
  keeps.
- **`data: { … }`** sets the machine's settings, which your dotfile
  templates read. Every key is declared with its default in the data
  schema, and `machine<Data>` / `profile<Data>` check it as you type; a
  typo is a compile error naming the machine and key either way
  ([Repo layout](Repo-Layout#data-one-place-for-per-machine-settings)).
- A machine is named by its hostname, and installing a program twice in
  one machine is an error. A host whose hostname can't be its name sets
  `LOADOUT_MACHINE` to it instead
  ([Repo layout](Repo-Layout#data-one-place-for-per-machine-settings)).

Live: [machines/](https://github.com/josemiguelo/.dotfiles/tree/master/machines)
— three profiles in `machines/profiles/`, and machines that do little more
than extend one.

## 7. Growing without losing the plot

- **Manifest files** go wherever `loadout.ts`'s `include()` globs reach,
  each holding any number of programs, scripts and installers. The live
  repo puts a tool's manifest where the tool lands: beside its dotfiles
  ([loadouts/private_dot_config/tmux/](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts/private_dot_config/tmux)),
  or behind a dot when it has none
  ([.ripgrep.loadout.ts](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.ripgrep.loadout.ts));
  what lands outside `$HOME` and belongs to no tool (a package manager's
  setup, hardware) goes in `loadouts/.etc/`
  ([.etc/t2/](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts/.etc/t2)),
  one per concern. Two programs, or two scripts, with one name are an
  error. See [Repo layout](Repo-Layout). Or keep each tool in one folder,
  manifest, scripts and dotfiles together
  ([Tool folders](Repo-Layout#tool-folders-a-tool-and-its-files-in-one-folder)).
- **Unused declarations**: `loadout repo compile` warns about what no machine
  uses — a profile nothing extends, a program or script nothing installs
  or runs, or a program a machine skips although it installs other programs
  the same way (a likely oversight):

  ```console
  $ loadout repo compile
   ✔  wrote loadout.lock.json
   !  program 'spotify': machine 'mac' installs other programs via 'brew-cask', but not spotify — if it's kept on purpose, say why: keepUnused: "…"
  ```

  The lock is written anyway. Kept on purpose? Say why where it's declared,
  and the warning goes:

  ```ts
  export const spotify = program("spotify", {
    description: "Spotify music streaming",
    installWith: [omarchyInstaller, brewCaskInstaller({ keepUnused: "for macOS; no Mac installs it yet" })],
  });
  ```

  A way to install that no machine uses at all (ripgrep with `aptInstaller`
  when none of your machines has apt) is never a warning: listing every
  true way is what `installWith` is for. `keepUnused` goes on a
  profile, program, way to install, script or installer. Everything a
  profile kept unused installs counts as used, and `keepUnused` on
  something a machine does use is a warning too.
- **What can wait**: a slow program or script the machine doesn't need
  right away (a big download, a build from source) gets `canWait` and a
  few words on why:

  ```ts
  export const stremio = program("stremio", {
    description: "Stremio media center",
    canWait: "a big Flathub download; nothing else needs it",
    installWith: [flatpakInstaller({ packageName: "com.stremio.Stremio" })],
  });
  ```

  `machine new` then sets up everything else first, programs and
  scripts, and only then installs and runs what can wait, under its own
  heading in the plan:

  ```console
  $ loadout machine new
  Plan for t2-macbook-omarchy:
    + git          [omarchy] omarchy pkg add git
    ~ setup-ssh    script
  Later, after everything above:
    + stremio      [flatpak] flatpak --user install -y flathub com.stremio.Stremio
    ~ android-sdk  script
  ```

  By the time the slow part starts, every question setup asks (sudo, a key's
  passphrase, a browser login) is behind you. Stop it there and the machine
  is set up; run `machine new` again to finish, or
  `--skip-later` to leave the later part out on purpose. `program install`
  and `script run` don't care: they do what you name, now.

  A step everything else needs can't wait: compile refuses a program that
  depends on one that waits, or a script that runs after one, and says how
  to fix it:

  ```console
  $ loadout repo compile
  error: Invalid manifest:
    - program 'tools' depends on program 'openssl-1.1', which is later: mark tools canWait too, or drop canWait from openssl-1.1
  ```

  `canWait` goes on the program or script itself, so it holds on every
  machine; a `notDuringSetup` script can't wait, since setup never runs
  it.
- **Cleaning up after a change**: when a change leaves something behind on
  the machines that had the old way (a folder, a rule outside your
  dotfiles), write the cleanup as a script whose check says it's gone, and
  mark it `deleteOnceDone: true`:

  ```ts
  export const removeKotlinLspDownload = script("remove-kotlin-lsp-download", {
    description: "no kotlin-lsp download outside Mason",
    runCommand: 'rm -rf "$HOME/.local/share/kotlin-lsp"',
    checkCommand: 'test ! -e "$HOME/.local/share/kotlin-lsp"',
    deleteOnceDone: true,
  });
  ```

  It's an ordinary script: pending where the old thing is still there,
  done (and never run) where it isn't, a fresh machine included. Once
  every machine that runs it reports it done in its state file, `loadout
  compile` tells you it has served its purpose:

  ```console
  $ loadout repo compile
   ✔  wrote loadout.lock.json
   !  script 'remove-kotlin-lsp-download' is done on every machine that runs it (mac, t2-macbook-omarchy): it says deleteOnceDone, so delete it
  ```

  A `deleteOnceDone` script needs a check (a module's counts), since done
  means the check passes. A step that only history can tell is needed
  (nothing on disk shows it) isn't a script: say it in the commit message.
- **Version floor**: when the repo starts needing a newer loadout, raise
  `minLoadoutVersion` in `loadout.ts`'s `repo()` in the same commit. Older
  binaries refuse the repo with the fix in the error (`run: loadout
  self upgrade`) instead of misreading it, and `loadout machine sync` runs that fix
  for you. A lock compiled by a newer loadout is refused the same way.

## 8. Your editor knows your manifest

Manifests are plain TypeScript, so your editor's TypeScript support is
loadout's editor support: the SDK's types and doc comments do the rest.

- **Mistakes as you type**: a misspelled reference, a setting that doesn't
  exist, a value of the wrong kind, a data key the schema doesn't declare
  (in a `machine<Data>` or `profile<Data>`), a way a program doesn't have
  (`setupBrew("linx")`), options a script doesn't take — marked on the
  line, unsaved buffers included:

  ```text
  installWith: [brewInstaller, omarchyInstallerr],
                               ~~~~~~~~~~~~~~~~~ Cannot find name 'omarchyInstallerr'. Did you mean 'omarchyInstaller'?
  ```
- **Everything completed**: inside `program("x", { ▮ })` you get its
  settings, each with its documentation on hover; in `installWith: [▮]`
  the installers, in `runAfter: [▮]` your programs and scripts, in a
  script's call its options, in a machine's `data: { ▮ }` your data
  settings. A reference from another file is imported for you as you
  complete it.
- **Go to definition and find references** work across the repo: from a
  machine's `tmuxPlugins` to the script, from the script to every machine
  and profile that runs it. Rename one export and every import follows.

The editor knows the types, not loadout's rules: two programs with one
name, a machine installing a program with several ways without saying
which, or a script run twice are `loadout repo compile`'s to catch, with the
file, line and column. Compile also refuses a setting that doesn't exist
even without an editor, and lists the ones that do:

```console
$ loadout repo compile
error: loadouts/private_dot_config/.ripgrep.loadout.ts:3,24: program 'ripgrep' has no setting 'install' (its settings: description, tags, dependsOn, installWith, versionCommand, versionRegex, searchPath, newerVersionCommand, upgradeCommand, updates, canWait, keepUnused)
```

`loadout repo init` sets it up: loadout's types are in
`node_modules/@types/loadout` (any loadout command that reads the repo
writes them), and `package.json` lists bun's types. Run `bun install` once in the repo for
those (only the editor needs them; loadout never does). Then any
TypeScript setup works:

- **VS Code**: nothing to add; open the repo.
- **Neovim 0.11 or later**: any TypeScript language server, e.g.
  `ts_ls` from nvim-lspconfig (`vim.lsp.enable("ts_ls")`) or `vtsls`;
  with LazyVim, the `lang.typescript` extra.
- **Anything else** that speaks LSP: its TypeScript server, rooted at the
  repo's `tsconfig.json`.

To check the whole repo from a shell, the way the editor does:

```console
$ bunx -p typescript tsc --noEmit -p .
```

## The invariant to keep

Every capability above is the same idea wearing different clothes: *declare
the loadout, and give every piece a check the tool can re-ask.* If you're
unsure where a check belongs — package database, version output, or a
hand-written module — the chain decides for you: the way's own check →
the installer's check → the program's `versionCommand`, and only when none
of those hold the truth do you write one yourself.

Verify anything you write with:

```console
$ loadout repo compile
$ loadout explain <name>       # exactly what the engine resolved
$ loadout program install <name> --dry-run
$ loadout script check <script>       # a script's check, nothing run
$ loadout machine status
```
