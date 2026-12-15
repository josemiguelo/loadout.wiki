# Repo layout

A loadout repo is yours to shape. Its manifests are TypeScript files that
go where they read best — including next to the dotfiles they maintain —
and one file at its root, `loadout.ts`, includes them. loadout runs them
itself, with the bun it's built with: no build files, no npm, nothing
to install. This page covers the shape;
[Writing your manifest](Writing-Your-Manifest) covers what goes in the
files.

The live example, [josemiguelo/.dotfiles](https://github.com/josemiguelo/.dotfiles),
is one repo for loadout *and* chezmoi:

```
.chezmoiroot          "loadouts" — chezmoi reads only loadouts/
loadout.ts            the repo: its name, state and dotfiles folders, the manifests it includes
loadout.lock.json     the compiled manifests — what loadout reads
tsconfig.json         for your editor: your manifests and scripts
package.json          for your editor: bun's types (bun install)
machines/             a file per machine, named by its hostname
  data.ts             every per-machine setting, with its default
  profiles/           a file per profile (omarchy.profile.loadout.ts, …)
    shared.loadout.ts   lists several profiles use
  state/              written by loadout, one file per machine
loadouts/             the whole loadout: the dotfiles (chezmoi's source), each tool's manifest where the tool lands
  private_dot_config/
    tmux/
      tmux.conf.tmpl
      .tmux.loadout.ts   tmux, tpack, tmux-plugins and its outdated source
      .loadout/          the modules that file runs (and their .rules.ts)
    .ripgrep.loadout.ts  a tool with no dotfiles
    .libvirt/            … and one with scripts of its own
      .libvirt.loadout.ts
      .loadout/
  .etc/               what lands outside $HOME and belongs to no tool: a folder
    t2/               per concern (hardware, a package manager's setup), shaped like the rest
lib/                  helpers the scripts share
```

`loadout repo init --configs <dir>` scaffolds the same shape, with a working
example and one `machines/machines.loadout.ts` for profiles and machines;
split it into a file per machine and per profile when it grows. Without
`--configs`, a repo with no dotfiles keeps its manifests in `installers/`
(how each package manager works), `programs/` (what to install) and
`maintenance/` (scripts). With it, the installers are in
`loadouts/.installers/`. Either way, `repo init` writes
the `tsconfig.json` and `package.json` too.

## `loadout.ts`: the repo itself

Every repo has a `loadout.ts` at its root, and it's where compiling
starts. It includes the other manifests, then says what the repo is with
`repo({ … })`, the last thing it does:

```ts
import { include, repo } from "loadout";
import { schema } from "./machines/data.ts";

// Every tool's manifest, then the machines and their profiles.
// A new file needs no import here.
await include("loadouts/**/*.loadout.ts", "machines/**/*.loadout.ts");

repo({
  name: "jm's machines",
  stateFolder: "machines/state",
  dotfiles: "loadouts",
  minLoadoutVersion: "1.0.0",
  data: schema,
});
```

- **`include(…)`** imports every file its globs match, in path order. `*`
  matches within a folder, `**` any depth, and both match dot files and
  dot folders too, so `.tmux.loadout.ts` and `.libvirt/.libvirt.loadout.ts`
  are found with no extra glob (`node_modules` never is). A glob that
  matches nothing yet is fine. Only what `loadout.ts` includes or imports
  is a manifest: nothing is discovered behind your back.
- **`stateFolder`** is the folder loadout writes each machine's state to.
  Required.
- **`dotfiles`** names your dotfiles folder (chezmoi's source), when the
  repo holds them; loadout then observes and applies them too
  ([Configs](#configs)). Or, with
  `{ tools, home, root, from }`, it keeps each tool's dotfiles in the tool's
  folder ([Tool folders](#tool-folders-a-tool-and-its-files-in-one-folder)).
- **`minLoadoutVersion`** is the oldest loadout that may read this repo
  ([Writing your manifest](Writing-Your-Manifest#7-growing-without-losing-the-plot)).
- **`data`** is the settings schema, usually kept in `machines/data.ts`
  ([below](#data-one-place-for-per-machine-settings)).

`repo()` takes nothing else: a setting it doesn't know is a compile error
that lists the ones it does.

Installers are declarations like the rest, in your repo's files: loadout
ships none. The SDK is inside
loadout, and so is `"loadout/script"`, the scripts' SDK: loadout provides
both whenever it runs your manifests or your scripts, so a repo always
compiles against the loadout that reads it. Your editor gets their types
from `node_modules/@types/loadout`, which git ignores with the rest of
`node_modules/`. loadout writes it whenever it reads the repo (`machine status`,
`repo compile`, the home screen, any command), so after an upgrade or on a
fresh clone the first command gives your editor that loadout's types.

`tsconfig.json` lists your manifests and scripts. Like `package.json`,
it's only for your editor: `bun install` brings bun's own types (its
`node_modules/` stays out of git)
([Your editor](Writing-Your-Manifest#8-your-editor-knows-your-manifest)).

## `loadout repo compile` and the lock

```console
$ loadout repo compile
 ✔  wrote loadout.lock.json
```

`repo compile` runs `loadout.ts` and writes `loadout.lock.json`: every
program, script and machine, fully resolved. Every other command reads the
lock, not the TypeScript. Commit it with the change that produced it: a
fresh machine needs only the loadout binary and a clone. Compiling takes a
moment and needs nothing but the binary (bun is inside it), so any machine
can edit the manifests.

A misspelled name is an error in your editor as you type it, and compile
refuses it too:

```console
$ loadout repo compile
error: loadouts/private_dot_config/zsh/.zsh.loadout.ts:6,62: ReferenceError: omarchyInstallerr is not defined
```

The manifest language's own rules are checked where you declare
something, the same way: one line naming the file, line and column:

```console
$ loadout repo compile
error: machines/profiles/omarchy.profile.loadout.ts:11,31: profile 'omarchy' installs 'fd' without saying how (it has: brew, omarchy): call an installer with it (brewInstaller(…)) or it with one of its own ways
```

What needs the whole picture is checked once everything is declared, one
line per problem:

```console
$ loadout repo compile
error: Invalid manifest:
  - machine 't2-macbook-omarchy' installs 'ripgrep' via 'omarchy', but it can't be installed that way (it can via: apt, brew, dnf, pacman)
…
```

The lock isn't written while anything is wrong. Forget to compile after an
edit and loadout notices:

```console
$ loadout machine status
error: the manifests changed since loadout.lock.json was written — run: loadout repo compile
```

Every file `loadout.ts` reaches counts, a helper, a script's rules or
`machines/data.ts` included. A lock written by a newer loadout is refused the same way, with
`run: loadout self upgrade`.

Compiling runs your manifests with nothing of your environment but `PATH`
and `HOME`, so the lock doesn't depend on who compiled it. Keep it that
way: a manifest declares, it doesn't read files, ask the network or look
at the clock. Compile never runs a script's module (it only notes which
file the module's `import()` names), but it does run its rules, to check
every call's options.

## Names and imports

Every declaration returns a typed reference. Export it, and any other file
imports it by relative path:

```ts
// loadouts/private_dot_config/.omarchy/.omarchy-apps.loadout.ts
import { script } from "loadout";
import { brave } from "../.brave.loadout.ts";

export const omarchyBrave = script("omarchy-brave", {
  description: "Brave, set up by Omarchy's browser installer",
  module: () => import("./.loadout/omarchy-brave.ts"),
  needsSudo: true,
  runAfter: [brave],
});
```

```ts
// machines/profiles/omarchy.profile.loadout.ts
import { omarchyBrave } from "../../loadouts/private_dot_config/.omarchy/.omarchy-apps.loadout.ts";

// … inside the profile
run: [omarchyBrave],
```

The name is the first argument: it's what the CLI, the lock and the state
files call it, and it's unique per kind across the repo (a second program
named alike is an error naming the first). The export is its camelCase
(`gitDelta` for `git-delta`), and it's how files refer to it: a misspelled
one is an editor error, and go to definition takes you to the declaration.
File names needn't be unique, and where a declaration sits carries no
meaning.

When the camelCase is taken or isn't a valid name, add a word:
`tryProgram` (`try` is a keyword), `n1passwordCli` (a name can't start
with a digit). A word for the kind also helps where a name would read
as something else: the live repo's `omarchyProfile` and `flatpakProgram`.

Within one file, declare a reference before a list uses it: TypeScript
can't read a `const` further down (your editor says so). Across files the
same goes for import cycles, so keep the direction one way: machines and
profiles import tools, never the reverse.

## Paths: relative to the folder that declares them

Everything a manifest file declares is relative to the folder the file
sits in:

```ts
// loadouts/private_dot_config/tmux/.tmux.loadout.ts
export const tmuxPlugins = script("tmux-plugins", {
  description: "tmux plugins tmux.conf declares",
  module: () => import("./.loadout/plugins.ts"),  // next to this file
  runAfter: [tmux, tpack],
});
```

Every path — the file a `module` or `rules` imports, a file named by
`runFile(…)`, a `repoFile(…)` value — is checked at compile and on every
load to exist inside the repo.
Commands run in that folder too, so a script reads its siblings by name. A
tool's manifest can move with its config and its scripts, with no edit
but the imports that point at it (many editors update those for you
when you move a file).

Every command also gets `LOADOUT_REPO` (the repo's root), `LOADOUT_FRAGMENT_DIR`
(the folder it runs in), `LOADOUT_MACHINE` and `LOADOUT_OS` (`linux` or
`macos`), so a shared helper is one line away:
`. "$LOADOUT_REPO/lib/helpers.sh"`. The live repo's scripts are TypeScript
and import theirs by name instead (`import { brewPrefix } from "#brew"`,
an `imports` entry in its
[package.json](https://github.com/josemiguelo/.dotfiles/blob/master/package.json)).

A program's command written by an installer runs in the installer's folder;
a way's own command or check runs in the program's. That's what lets
an installer keep a helper script beside it
([.homebrew/](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts/private_dot_config/.homebrew)).

## Manifests where the tool lands

With chezmoi, everything about a tool can live in one place: where the
tool lands in `$HOME`. Its manifest is named after it, with a leading dot
(`.tmux.loadout.ts`), and its scripts go in `.loadout/` beside it. Both
start with a dot, and chezmoi never deploys dot entries that aren't its own
special files, so they stay in the repo and never reach `$HOME`. A change
to a tool (its config, its plugins, the script that keeps them in sync) is
then one folder and one commit.

A tool with dotfiles keeps its manifest beside them, even when its config
is one file in a shared folder (`.starship.loadout.ts` beside
`starship.toml`). A tool with **no** dotfiles goes to the same spot behind a
dot, `~/.config` unless its home is elsewhere:

- just a program: a file, `private_dot_config/.ripgrep.loadout.ts`
  ([live](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/.ripgrep.loadout.ts));
- with scripts or files of its own: a dot folder,
  `private_dot_config/.libvirt/` holding `.libvirt.loadout.ts` and `.loadout/`
  ([live](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts/private_dot_config/.libvirt)).

When it gains a config, drop the dot, as ngrok did
([private_ngrok/](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts/private_dot_config/private_ngrok)).
Don't use a plain folder holding only a manifest: chezmoi would create it,
empty, in `$HOME`.

An app keeps its place even when its work happens outside `$HOME`:
virtualization's services live in `.libvirt/`, the ssh server beside the
ssh client's setup in `.ssh/`. What lands outside `$HOME` and belongs to
no tool (a package manager's setup, hardware) goes in `loadouts/.etc/`,
a folder per concern
([.etc/t2/](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts/.etc/t2),
[.etc/keychron/](https://github.com/josemiguelo/.dotfiles/tree/master/loadouts/.etc/keychron)), so
the whole loadout lives in one folder. A manifest file holds any number of
programs, scripts and installers, and the folders are only for you: loadout
runs what a machine names, wherever it lives.

## Tool folders: a tool and its files in one folder

The layout above files a tool where its files land, so a tool whose files
land in several places (zsh's `~/.zshenv` and `~/.config/zsh/`, tmux's
config and its scripts in `~/.local/bin`) is spread across chezmoi's tree.
You can turn it around: one folder per tool, holding its manifest, its
scripts and its dotfiles, for `$HOME` and for `/`.

**Which to pick.** Where-it-lands needs nothing built: a plain `chezmoi
apply` works on a fresh clone. Tool folders keep a tool in one place and
can put files in `/` through chezmoi, in exchange for a source loadout
builds and `loadout chezmoi` for chezmoi's own commands that write the
source.

```
loadouts/
  zsh/
    zsh.loadout.ts            its programs and scripts
    .loadout/                 their scripts
    home/                     chezmoi source rooted at $HOME
      dot_zshenv.tmpl                  → ~/.zshenv
      private_dot_config/zsh/…         → ~/.config/zsh/…
  keychron/
    keychron.loadout.ts
    root/                     chezmoi source rooted at /
      etc/udev/rules.d/50-keychron-hid.rules   → /etc/udev/rules.d/…
  tmuxinator/
    home/…                    dotfiles and nothing to install: no manifest needed
```

Declare it in `loadout.ts`:

```ts
await include("loadouts/*/*.loadout.ts", "machines/**/*.loadout.ts");

repo({
  name: "my machines",
  stateFolder: "machines/state",
  dotfiles: { tools: "loadouts/*", home: ".chezmoi-home", root: ".chezmoi-root" },
  minLoadoutVersion: "1.0.0",
});
```

- **`tools`** is a glob: every folder it matches is a tool, named after its
  folder. `home/` and `root/` are both optional: a tool with only scripts
  has neither. A tool can have several manifests (`omarchy-shell.loadout.ts`,
  `omarchy-webapps.loadout.ts`); none needs a leading dot any more.
- **`home/` and `root/` are plain chezmoi source**: chezmoi's names
  (`dot_`, `private_`, `executable_`, `modify_`, `exact_`…), templates with
  the same data (`includeTemplate "loadout/machine"`), and a
  `.chezmoiignore` and `.chezmoiremove` of their own, at the top of `home/`
  or `root/`. Their patterns are relative to `$HOME` or `/`, not to the
  tool, so a pattern can reach another tool's files; keep each to its own.
- **`root`** is needed once any tool has `root/`. Nothing in `root/` may land
  under `/home` or `/Users`: that's `home/`'s.
- **A folder in a tool that isn't `home/` or `root/`** (other than a dot
  folder like `.loadout/`) is a compile warning: a misspelt `hom/` would
  otherwise deploy nothing.
- **Clashes are compile errors**: two tools landing the same file
  (`~/.zshenv is in both bash and zsh`), or naming one place two ways
  (`~/.config is dot_config in bash and private_dot_config in zsh`).

**loadout builds chezmoi's sources** from them: `.chezmoi-home` from every
`home/`, `.chezmoi-root` from every `root/`, as symlinks to your files. Every
loadout command brings them up to date, so they aren't committed. Ignore
them, and point `.chezmoiroot` at the home build so a plain `chezmoi` reads
it:

```gitignore
.chezmoi-home/
.chezmoi-root/
```

```console
$ echo .chezmoi-home > .chezmoiroot
```

Until a loadout command has run in a checkout, there's no build, and a plain
`chezmoi` sees no dotfiles at all, without saying so. That's a fresh clone, a
new worktree (`loadout --repo <worktree> repo compile` builds one), and a new
machine, whose bootstrap clones first, builds, then applies:

```console
$ chezmoi init you/dotfiles                                   # clone only, no --apply
$ loadout --repo ~/.local/share/chezmoi machine explain >/dev/null    # builds .chezmoi-home
$ chezmoi apply                                               # or: loadout config apply
```

Your `$HOME` configs keep their names in `machine status` (`zsh` for
`~/.config/zsh`, `.zshenv`), whichever tool holds them; only what a tool
puts in `/` is named after the tool (`/keychron`, see
[Files outside `$HOME`](#files-outside-home)).

Edit the files in the tool folders; for chezmoi's own commands that write
the source (`re-add`, `add`, `chattr`, `forget`), use
[`loadout chezmoi`](#loadout-chezmoi).

### Commands: TypeScript files in your PATH

A tool's own commands (tmux's `tmux-goto`, a `vpn-up`) can be TypeScript
files in its folder. Declare where they are and where they land, once:

```ts
repo({
  name: "my machines",
  stateFolder: "machines/state",
  dotfiles: {
    tools: "loadouts/*",
    home: ".chezmoi-home",
    commands: { files: "loadouts/*/.loadout/bin/*.ts", into: ".local/bin" },
  },
});
```

```
loadouts/tmux/
  tmux.loadout.ts
  .loadout/bin/tmux-goto.ts      → ~/.local/bin/tmux-goto
```

- **`files`** is a glob from the repo root. Each file it matches is a
  command named after its file without the extension: `tmux-goto.ts` is
  `tmux-goto`.
- **`into`** is the folder they land in, relative to `$HOME`.
- **The files need no `#!` line** and no executable bit. loadout writes a
  small script for each into the home build, which chezmoi applies like any
  other file:

  ```sh
  #!/bin/sh
  # Written by loadout for the command tmux-goto from loadouts/tmux/.loadout/bin/tmux-goto.ts; don't edit.
  exec '/home/you/.local/bin/loadout' bun '/home/you/dotfiles/loadouts/tmux/.loadout/bin/tmux-goto.ts' "$@"
  ```

  It runs your file with [`loadout bun`](Writing-Your-Manifest#4-scripts-the-non-package-half-of-a-loadout),
  in a few milliseconds, with `"loadout/script"` and your `package.json`
  imports, from any terminal, tmux or window manager, whatever its PATH.
- **It always runs your main checkout's copy**, even when you compile in a
  feature worktree, so removing the worktree breaks nothing. Only a command
  the main checkout doesn't have yet runs from the worktree; once it's
  merged, a loadout command there and an apply point it home. Each change
  to a command's file is live at once: no apply needed.
- **Every loadout command keeps these scripts current**: a new file gets
  one, a deleted file's goes, and they follow loadout if it moves. A script
  keeps the loadout it names while that one is still there, so a loadout
  you build and try against your repo leaves them alone. Apply to put the
  change in `$HOME`.
- **The folders of `into` take the names your tools already use**
  (`private_dot_local/bin/` when a tool ships one); with none, plain ones
  (`dot_local/bin/`).
- A glob that matches nothing is a compile warning; a folder in a tool that
  holds commands isn't.
- **In a child repo**, its own commands run from the child's checkout and
  its parent's from the parent's.

Moving a command in: delete the copy a tool ships in `home/`
(`private_dot_local/bin/executable_tmux-goto`), or compile says both land
the same file; its `#!` header can go too. Commands need loadout 1.2.0 or
later (`minLoadoutVersion: "1.2.0"`); an older one refuses the setting by
name.

### Moving an existing repo in

Tools move one at a time; nothing on your other machines changes but a
`machine sync`.

1. Move the chezmoi tree aside, out of the folders the `tools` glob matches
   (`git mv loadouts legacy`), and fix `include()` and the imports that
   pointed into it.
2. Set `dotfiles: { tools: "loadouts/*", home: ".chezmoi-home", root:
   ".chezmoi-root", from: "legacy" }`: `from` merges that tree into the home
   build as it is. Point `.chezmoiroot` at `.chezmoi-home`, add the builds to
   `.gitignore`, and delete the old committed `legacy/.chezmoidata/loadout.json`
   and `legacy/.chezmoitemplates/loadout/` (loadout writes them into the
   build now).
3. `loadout repo compile`; `loadout machine status` should show no new drift.
4. Move a tool: its files into `loadouts/<tool>/home/…` (or `root/…`) at the
   same chezmoi path, its manifest and `.loadout/` beside them. Compile and
   check `machine status` after each.
5. When `legacy/` is empty, drop `from`.

What a `.etc/<concern>/` folder held becomes a tool named after the concern
(`loadouts/t2/`). `loadout repo init --configs` still scaffolds the where-it-lands
layout.

## Machines and profiles

They live in `machines/` in the live repo, a file each
([machines/](https://github.com/josemiguelo/.dotfiles/tree/master/machines)),
or in one `machines/machines.loadout.ts` in a small repo. A **machine** is a real
host, named by its hostname (or by `LOADOUT_MACHINE`, below); a **profile** is what machines of a kind share. A machine
extends a list of profiles, sets its `data`, and says what it installs and
runs (see
[Writing your manifest](Writing-Your-Manifest#6-machines-and-profiles-loadouts-shared-per-kind)):

```ts
// machines/omarchy-vm.loadout.ts
import { machine } from "loadout";
import type { Data } from "./data.ts";
import { sshKey } from "../loadouts/.ssh/.ssh.loadout.ts";
import { omarchyProfile } from "./profiles/omarchy.profile.loadout.ts";

// A libvirt VM for testing a new-machine setup end to end: plain Omarchy, no
// T2 hardware, plus the ssh key.
machine<Data>("omarchy-vm", {
  extends: [omarchyProfile],
  run: sshKey("id_ed25519"),
});
```

## `data`: one place for per-machine settings

The data schema declares every setting a machine may have, with its
default, as a plain value: `false` for yes or no, a string, a number, a
list. A tool's settings nest under its name:

```ts
// machines/data.ts
export const schema = {
  // An Omarchy machine.
  omarchy: false,
  work: false,

  kitty: {
    // background_opacity
    opacity: 0.85,
  },
};

export type Data = typeof schema;
```

`loadout.ts` hands it to `repo({ data: schema })`. Machines and profiles
override it with `data: { work: true }`, or `data: { kitty: { opacity: 0.9 } }`
for a nested one. Written as `machine<Data>(…)` and `profile<Data>(…)`,
they're checked against its type as you type, and a misspelled key or a
value of the wrong kind is a compile error naming the machine and the key
either way. `loadout machine explain` shows a machine's merged settings.

Dotfile templates read the same settings, so the hostname never appears
inside a template. With `dotfiles` set, `loadout repo compile` also writes
`loadouts/.chezmoidata/loadout.json`, which chezmoi hands every template as
`.loadout`: `.loadout.defaults`, and each machine's merged settings under
`.loadout.machines.<hostname>`. It also writes a partial that picks this
machine's settings, `loadouts/.chezmoitemplates/loadout/machine`, so a
template reads them like this:

```
{{ if (includeTemplate "loadout/machine" . | fromJson).omarchy }}
dynamic_background_opacity yes
{{ end }}
background_opacity {{ (includeTemplate "loadout/machine" . | fromJson).kitty.opacity }}
```

The partial picks the machine loadout runs as: `LOADOUT_MACHINE` (what
`--machine` reads) when it's set, else the hostname. A host whose hostname
can't or shouldn't be its name (a work laptop's asset tag, `localhost` under
proot) exports `LOADOUT_MACHINE` from its shell's startup, and loadout and a
plain `chezmoi apply` then agree on it. A machine this repo doesn't declare
but a [child repo](#a-private-child-repo) does gets its settings from the
child's lock, through `LOADOUT_REPO`.

A host no repo declares gets the defaults. Commit both files with
the lock and never edit them: loadout refuses to run when they don't
match. With [tool folders](#tool-folders-a-tool-and-its-files-in-one-folder),
both are written into the home build instead, which isn't committed: there's
nothing to commit. `loadout repo init --configs` starts a repo set up this way. Live:
[loadouts/private_dot_config/kitty/kitty.conf.tmpl](https://github.com/josemiguelo/.dotfiles/blob/master/loadouts/private_dot_config/kitty/kitty.conf.tmpl).

## Configs

With `dotfiles` set, loadout reads your dotfiles through chezmoi, using that
folder as chezmoi's source. chezmoi comes with loadout, so there's nothing
to install, and every machine runs the same version: `loadout chezmoi
--version` says which, and a new loadout can bring a new one. Each top-level config is one entry: a folder
under `~/.config` is named after the folder (`tmux`, `nvim`), anything else
after its first path segment (`.zshenv`, `.local`). What exists is
chezmoi's call: `.chezmoiignore` leaves a config out on a machine, and
nothing is opted in.

```console
$ loadout machine status
…
  CONFIG                STATUS
  ✔  kitty              applied
╭───────────────────────────────╮
│ ✘  zsh                drifted │
│      .config/zsh/.zshrc       │
╰───────────────────────────────╯
```

**Drifted** means `loadout config apply` would change those files: you pulled a
change, or edited one here.

```console
$ loadout config apply zsh          # write that config (no names: all of them)
$ loadout config explain zsh        # its files, and its last verdict
$ loadout machine diff               # every machine's configs side by side
```

On the home screen, the **configs** row opens the same list with the
drifted ones ticked; enter applies them.

`config apply`, `machine sync` and the configs row stop when a file they'd replace was
edited on this machine, and name it. Keep your edit with
`loadout chezmoi re-add <file>`, or take the repo's with `loadout config apply --force`. When chezmoi can't
answer (a template error, say), the configs are **not checked**, and `machine status` says so once.

### Files outside `$HOME`

With [tool folders](#tool-folders-a-tool-and-its-files-in-one-folder), a
tool's `root/` lands in `/`, as root, and shows up as its own config,
named after the tool:

```console
$ loadout machine status
…
  CONFIG                STATUS
╭─────────────────────────────────────────────────────╮
│ ✘  /keychron          drifted                       │
│      /etc/udev/rules.d/50-keychron-hid.rules        │
╰─────────────────────────────────────────────────────╯
  ✔  zsh                applied
$ loadout config apply /keychron     # asks for your sudo password first
```

- **`machine status`** checks them as you, without sudo. A file only root can read
  (a sudoers snippet, a VPN key) makes its config **not checked**, and the
  rest are checked as usual.
- **sudo is asked only when something in `/` would change.** `config apply`
  and `machine sync` ask first, once. So `machine sync` is unattended-safe until a `/` config
  is pending: then it needs your password.
- **`machine new`** applies them after the core programs are installed
  (so no package overwrites them) and before the core scripts run (so a
  script can rely on them). Your `$HOME` configs aren't part of setup: the
  bootstrap applies those.
- **Folders that are already there keep their owner and permissions**, and
  macOS's `/etc` stays a symlink. Only a folder chezmoi creates, or one you
  name with `private_`, `exact_`…, gets the mode chezmoi gives it.
- **Every machine gets them.** Keep one off a machine with a `.chezmoiignore`
  at the top of the tool's `root/`:

  ```
  {{ if ne .chezmoi.os "linux" }}
  etc/udev
  {{ end }}
  ```
- **What a file needs once written** (reloading udev, restarting a service)
  is the tool's own script: it has a check, `machine status` shows it, and
  `machine new` runs it right after the file lands. A chezmoi
  `run_onchange_` script in `root/` runs only on a whole `loadout
  config apply` or `machine sync`.
- **Templates** in `root/` are rendered as root when applied and as you when
  checked, so `.chezmoi.username` differs between the two. Use
  `{{ env "LOADOUT_USER" }}`, the same on both sides.

### `loadout chezmoi`

`loadout chezmoi <command>` is chezmoi over your repo's configs, from any
checkout (`loadout --repo <checkout> chezmoi …`), with the chezmoi loadout
carries. Your scripts find that one too: every command loadout runs has
`chezmoi` on its PATH, as it has `bun`. Want plain `chezmoi` in your shell?
Link it: `ln -s ~/.local/share/loadout/bin/chezmoi ~/.local/bin/chezmoi`. With tool folders it also
keeps chezmoi and the folders in step:

```console
$ loadout chezmoi diff                          # $HOME's and /'s
$ loadout chezmoi re-add ~/.config/zsh/.zshrc   # the edit lands in the tool's folder
 ✔  ~/.config/zsh/.zshrc → loadouts/zsh/home/private_dot_config/zsh/dot_zshrc
$ loadout chezmoi add --tool zsh ~/.zprofile    # a new file goes into a tool's folder
 ✔  ~/.zprofile → loadouts/zsh/home/dot_zprofile
$ loadout chezmoi chattr +private ~/.zprofile   # renames the tool's file
 ✔  loadouts/zsh/home/dot_zprofile → loadouts/zsh/home/private_dot_zprofile
$ loadout chezmoi forget ~/.zprofile            # deletes it from the tool's folder
 ✔  removed loadouts/zsh/home/private_dot_zprofile
$ loadout chezmoi source-path ~/.zshenv         # the tool's file, not the build's
```

- **Paths** can be relative to where you are (`cd ~/.config && loadout chezmoi
  apply zsh`). A path outside `$HOME` goes to the `/` configs; with no path,
  `apply`, `machine diff`, `machine status` and the like cover both.
- **`apply` to `/`** goes as root (sudo asked first), keeps your flags
  (`--dry-run`, `--verbose`, `--force`), and applies only what you name: a
  file, or a folder of them.
- **Carried over to the tool's folder:** what `re-add`, `add --tool <tool>`,
  `merge`, `merge-all`, `chattr`, `forget` and `edit` write (and `manage` and
  `unmanage`, their aliases). `add` without `--tool` doesn't know where a new
  file goes, so it stops before changing anything.
- **chezmoi skips templates on `re-add`:** for a `.tmpl`, edit the tool's file,
  or `loadout chezmoi merge <file>`.
- **Refused**, each saying what to run instead: `repo init`, `update` (run
  `loadout machine sync`), `upgrade`, `purge`, `git` and `push` (run git in the repo),
  `destroy`, `import`, and the flags that would point chezmoi elsewhere
  (`--source`, `--destination`, `--config`, `--persistent-state`, `--cache`,
  `--working-tree`).

**When a command stops**

| You see | Why | Do |
|---|---|---|
| `chezmoi wrote .chezmoi-home/…, not loadouts/<tool>/home/…` | a plain `chezmoi re-add` or `merge` wrote into the build | keep it: `loadout chezmoi re-add <file>`; drop it: delete the build's file (the next command links it again) |
| `.chezmoi-home/… is from no tool` | a plain `chezmoi add`, or `loadout chezmoi add` without `--tool` | `loadout chezmoi add --tool <tool> <file>`, or delete the build's file |
| `… doesn't match the tool folders — run: loadout repo compile` | the build couldn't be written (a read-only checkout) | `loadout repo compile` where you can write |
| `~/.x is in both a and b` / `… is dot_x in a and private_dot_x in b` | two tools land one file | keep it in one tool |
| `tool <t> has root/, and dotfiles has no root to build it into` | a tool has `root/` | add `root: ".chezmoi-root"` to `dotfiles` |
| `<t>: /home is in a home: it goes in home/` | `root/` holds a home path | move it to the tool's `home/` |
| `~/.local/bin/x is private_dot_local/bin/executable_x in t and the command …/x.ts` | a tool still ships the command's file | delete the tool's copy |
| `commands a/x.ts and b/x.ts share the name x` | two command files, one name | rename one |
| `command …/x y.ts is named 'x y', and a command's name is …` | a name a shell can't carry | rename it: letters, digits and `. _ + -` |
| `chezmoi wrote .chezmoi-home/…/executable_x, where loadout keeps the command x` | a plain `chezmoi re-add` or `merge` over a command | delete the build's file, and change the command's `.ts` instead |

## State

`machines/state/<machine>.json` (the folder `repo({ stateFolder })` names) is
what loadout observed on that machine — written by `machine status`, committed by
`machine sync`, compared by `machine diff`. Nothing hand-edited goes
there, or in the lock.

Only a machine the repo declares gets one. Point loadout at the wrong repo
and it says so, and writes nothing:

```
$ loadout --repo ~/dotfiles machine status     # LOADOUT_MACHINE=other-box
error: machine 'other-box' is not declared in the repo /home/you/dotfiles (it declares: laptop, desktop): nothing was written. Check --repo / $LOADOUT_REPO and --machine / $LOADOUT_MACHINE point at the right ones, or declare it (machine "other-box" { … }) and run: loadout repo compile
```

That holds for `machine status`, `machine sync`, `config apply` and
`installer upgrade`. `machine status --no-write` still looks, with a warning.
`machine status` and `machine diff` also warn about a state file whose machine
the repo doesn't declare: delete it, or declare the machine.

## A private child repo

A public repo can't hold what one machine must keep private: a work
laptop's employer and client names, the private repos it works in, its
corporate CA. A **child repo** holds them. It's a private loadout repo of
its own that builds on the public one, its **parent**: its machines use the
parent's programs, scripts, installers, profiles and data schema, imported
from the parent's checkout, and add their own programs, scripts and
dotfiles. The parent never knows it
exists, and nothing of the child is ever written into it.

The child names its parent in its own `loadout.ts`, in `repo()`:

```ts
import { include, repo } from "loadout";

await include("loadouts/**/*.loadout.ts", "machines/**/*.loadout.ts");

repo({
  name: "work",
  stateFolder: "machines/state",
  dotfiles: "loadouts",
  // The repo this one builds on.
  parent: { name: "dotfiles", path: "~/.local/share/chezmoi" },
});
```

Its manifests import the parent's declarations from the parent's checkout
through the `"parent/…"` alias in its `tsconfig.json`, typed like its own:

```ts
// machines/other-box.loadout.ts
import { machine } from "loadout";
import type { Data } from "parent/machines/data.ts";
import { macos } from "parent/machines/profiles/macos.profile.loadout.ts";
import { workCli } from "../loadouts/private_dot_config/.work-cli.loadout.ts";

machine<Data>("other-box", {
  extends: [macos],     // the parent's profile
  data: { work: true }, // the parent's data schema
  install: [workCli],   // a program of the child's
});
```

`loadout repo init --parent ~/.local/share/chezmoi --name dotfiles` scaffolds
one, the alias included. On the child's machine `LOADOUT_REPO` points at the child; loadout
finds the parent at its `path`.

- **Compile** runs the parent's `loadout.ts`, then the child's. A name
  both repos declare, a machine in both, or a `data` schema in the child is
  refused: the schema is the parent's. A parent whose own lock is stale is
  refused too: compile it first. So is a parent whose manifests aren't
  TypeScript yet: migrate it first. The child's warnings are about its own declarations only.
- **Where things run**: a parent's script runs in the parent's checkout,
  with the parent's `LOADOUT_REPO`, as it would in the parent itself;
  every command also sees `LOADOUT_PARENT`.
- **A parent edit** the child hasn't compiled is refused like a stale lock;
  `machine sync` pulls the parent and compiles the child when that happens, and
  commits the lock with the state. The child's machine needs nothing but
  loadout for that.
- **Your editor** gets loadout's types in both checkouts: compile and every
  command on the child write `node_modules/@types/loadout` into the
  parent's too (git ignores it, and it's the same in every repo). Run
  `bun install` once in each checkout for bun's types.
- **Dotfiles** come from both repos: the parent's `loadouts/` and the
  child's, applied in that order. A file both repos manage is refused, by
  name. A plain `chezmoi apply` applies the parent's, rendered for the
  child's machine through `LOADOUT_REPO`; `loadout config apply` applies both.
  When the parent uses tool folders, the child builds them into its own
  `.loadout-parent/` (add it to the child's `.gitignore`): nothing of the
  child's is ever written in the parent. A plain `chezmoi apply` then reads the parent's own
  build, which only a loadout command run on the parent refreshes
  (`loadout --repo <parent> machine explain`), so prefer `loadout config apply`.
  `loadout chezmoi` in the child covers the child's own files.
  A file of the child's that extends one of the parent's (a zsh snippet, a
  Neovim spec) goes where the parent's config already loads extra files.
- **The fleet**: `machine diff` and the home screen show the parent's machines
  beside the child's. The child's machine's state lives in the child only;
  `machine sync` never commits or pushes the parent.
