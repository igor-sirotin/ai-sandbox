<img src="docs/icon.svg" width="64" height="64" alt="">

# Coding agent sandbox

Isolated Linux VMs for running coding agents — [Claude Code](https://claude.com/claude-code),
[OpenCode](https://opencode.ai) — with their permission prompts turned off,
**one VM per project**. Each project has its own GitHub identities, tokens, and
signing key. Built on [Lima](https://lima-vm.io) (Apple Virtualization.framework):
each sandbox is a real, persistent, *mutable* VM — install whatever you want and
it sticks. Networking survives VPNs.

Agents share a project's VM, workspace, git identity and signing key — the VM is a
*project* boundary, not a per-agent one.

**Contents**

- [Requirements and install](#requirements-and-install)
- [Quick start](#quick-start)
- [Commands](#commands)
- [Agents](#agents)
- [Per-project GitHub identities](#per-project-github-identities)
- [GPG commit signing](#gpg-commit-signing)
- [Work in the VM from your IDE](#work-in-the-vm-from-your-ide)
- [GUI apps](#gui-apps)
- [Moving files in and out](#moving-files-in-and-out)
- [Toolchains (baked in by provisioning)](#toolchains-baked-in-by-provisioning)
- [Keeping a VM's GitHub access narrow](#keeping-a-vms-github-access-narrow)
- [Isolation & security](#isolation--security)
- [License](#license)

## Requirements and install

- A Mac: the VMs run on Apple's Virtualization.framework, and tokens are kept in the macOS Keychain.
- [Lima](https://lima-vm.io): `brew install lima`. Voice input (`sandbox <project> mic`) needs v2.3.0 or
  newer; everything else works on older versions too.

```sh
git clone https://github.com/igor-sirotin/ai-sandbox.git
mkdir -p ~/.local/bin
ln -s "$PWD/ai-sandbox/sandbox" ~/.local/bin/sandbox    # ~/.local/bin must be on your PATH
```

VMs live in `~/.lima/ai-sandbox-<project>/`. To spin up new projects faster you can provision one VM and
`limactl clone` it.

## Quick start

```sh
sandbox new           # interactive: asks for a project name, GitHub user/email/token,
                      # default agent, builds the VM, sets up GPG commit signing
sandbox acme          # start the VM and open the project's default agent
sandbox acme opencode    # ...or a specific one
```

`sandbox new` walks you through everything and writes `projects/acme.conf` for
you. The rest is day-to-day use.

## Commands

```sh
sandbox new                    # guided setup (name, identities, tokens, agent, VM, keys)
sandbox ls                     # list all sandbox VMs
sandbox agents                 # list the agents this launcher knows about
sandbox secret set <name>      # store/replace a token in the macOS Keychain
sandbox secret rm  <name>      # remove a stored token
sandbox <project>              # start (if needed) and open the default agent
sandbox <project> <agent>      # open a specific agent (claude, opencode, ...)
sandbox <project> agent        # list agents + whether they're installed in this VM
sandbox <project> agent install <name>   # install an agent into the VM
sandbox <project> agent default <name>   # set the project's default agent
sandbox <project> agent run <name> [args...]  # run an agent explicitly
sandbox <project> daemon       # background daemons (Claude Remote Control): state of each
sandbox <project> daemon logs [-f]        # journal of a background daemon
sandbox <project> daemon restart|off      # restart, or stop and disable one
sandbox <project> mic          # microphone passthrough for voice input: status | on | off
sandbox <project> shell        # interactive shell in the VM
sandbox <project> code [path]  # open VS Code (Remote-SSH) in the VM
sandbox <project> up           # create/start the VM (auto-applies identities)
sandbox <project> auth         # re-apply identities/tokens (after edits/rotation)
sandbox <project> secret [user]  # replace a token (e.g. expired), then auth + audit
sandbox <project> keys         # (re)create GPG signing key, add to GitHub, verify
sandbox <project> set-email <email>  # change the git email (regenerates the GPG key)
sandbox <project> rename <new>       # rename the project (config, VM, Keychain items)
sandbox <project> migrate            # rename an old claude-<project> VM to ai-sandbox-<project>
sandbox <project> session            # list the Claude sessions in the VM
sandbox <project> session copy <id|--all> <other-project>  # copy sessions to another VM
sandbox <project> session export <id|--all> [file|-]       # sessions to a file, for another machine
sandbox <project> session import <file|-> [--no-register] # load such an export
sandbox <project> session register <id...|--all> [--running]  # show sessions in the agent view
sandbox <project> config [--edit]    # show (or edit) the project's config file
sandbox <project> audit              # report which GitHub credential the VM holds
sandbox <project> exec 'go test ./...'
sandbox <project> status       # VM status
sandbox <project> stop         # stop (disk kept)
sandbox <project> destroy      # delete the VM and everything in it
```

`<project>` maps to an isolated Lima VM `ai-sandbox-<project>`. Only **known**
projects (one with a config, or an existing VM) are accepted — an unrecognised
name is an error listing the known projects, so a typo can't silently provision
a whole new VM. Use `sandbox new <project>` to create one.
(`sandbox` = the `sandbox` script in this repo, symlinked into `~/.local/bin`;
it finds its data (`agents/`, `projects/`, `lima/`) next to itself, or in
`$AI_SANDBOX_ROOT` if set.)

### Renaming a project

```sh
sandbox acme rename widgets
```

Renames all three things a project's name is attached to: `projects/acme.conf`
becomes `projects/widgets.conf`, the VM `ai-sandbox-acme` becomes `ai-sandbox-widgets`,
and the Keychain items `acme-<user>` become `widgets-<user>` (asked for
separately, and the config's `--token-keychain` values are repointed for you).
A token that another project's config also references keeps its name.

The VM has to be stopped — you're offered to stop it. Lima has no rename, so the
instance is cloned under the new name and the old one deleted; on APFS the clone
reflinks the disk, so nothing is copied twice. Nothing inside the VM changes:
the workspace, tokens and GPG signing key are the same ones, and no `auth` or
`keys` re-run is needed. The guest's own hostname keeps saying `lima-ai-sandbox-acme`
until the VM is re-created — cosmetic.

Background daemons name their session after the project (`sandbox-acme` on
claude.ai), so the next start re-installs them as `sandbox-widgets`; the rename
says so when the project runs any.

A config symlinked out of a dotfiles checkout stays a symlink, renamed in place.

### VMs from before the `ai-sandbox-` prefix

VMs used to be called `claude-<project>`. They keep working as they are: when a
project has no `ai-sandbox-<project>` VM but does have a `claude-<project>` one,
every command uses the old one, and `sandbox ls` lists both kinds and names the
projects still on the old name. Only new VMs get the new name. To move one over:

```sh
sandbox acme migrate      # claude-acme -> ai-sandbox-acme
```

Same mechanism as a rename (VM stopped, cloned, old one deleted), but only the
VM's name changes — config, Keychain items and daemon names stay put. Afterwards
the ssh host is `lima-ai-sandbox-acme`, so re-pick it in VS Code / JetBrains and
update any `scp`/`rsync` aliases. `rename` also moves a project onto the new
prefix.

## Agents

Each agent is one file in [`agents/`](agents/) — `agents/<name>.conf` — declaring
how to install and launch it:

```sh
# agents/opencode.conf
agent_desc    'OpenCode (open source, multi-provider)'
agent_bin     opencode
agent_path    '$HOME/.opencode/bin'
agent_install 'curl -fsSL https://opencode.ai/install | bash'
agent_launch  'exec opencode "$@"'
```

**Adding an agent is a new file — nothing else changes.** Values run *inside* the
VM, so keep `$HOME` single-quoted; it's expanded by the VM's shell. An agent may
also declare `agent_daemon '<command>'` — a server the VM keeps running with
nobody attached (see [Background daemons](#background-daemons--remote-control)).

Agents are installed **into the VM on first use**, not by the Lima template. That
means VMs you created months ago pick up newly added agents too — a template edit
would only ever reach *new* VMs. The first launch of an agent takes an extra
~20-30s to download it; after that it's instant, and each agent self-updates from
`$HOME` inside its VM.

Set the agent a bare `sandbox <project>` opens with `use_agent` in the project
config (or `sandbox <project> agent default <name>`); absent, it's `claude`.

Arguments pass straight through — `sandbox acme opencode run "..."`,
`sandbox acme claude --model opus`. For Claude they go to `claude agents` (the
agent view), so flags of the plain `claude` CLI such as `--resume` don't apply;
run those from `sandbox <project> shell` in `~/workspace`.

> Built-in commands are matched before agent names, so an agent can never shadow
> `shell`, `status`, etc. If one is named after a command, reach it with
> `sandbox <project> agent run <name>`; `sandbox agents` flags the clash.

Agents are launched with `SHELL=/bin/bash`. They run their commands in `$SHELL`,
so changing the VM user's login shell (to zsh, say) changes your own sessions
and IDE terminals, not how an agent's commands are parsed.

### Permissions

Both agents are launched with approval prompts off — that's the point of the VM.
Claude Code gets `--dangerously-skip-permissions`; OpenCode's TUI has no such flag,
so first install writes `"permission": "allow"` into
`~/.config/opencode/opencode.json` (only if absent, so edits inside the VM stick).

### Agent credentials

Nothing to configure: log in inside the VM the first time (`/login` for Claude,
`/connect` for OpenCode) and it persists, because the VM is mutable. Claude keeps
this in `~/.claude`, OpenCode in `~/.local/share/opencode/auth.json`. These are
per-VM, so projects don't share agent credentials any more than they share tokens.

> Browser-based sign-in in a headless VM prints a URL — open it on the host and
> paste the code back. API-key auth avoids the round trip.

### Moving Claude sessions between VMs

Each VM keeps its own Claude conversations (`~/.claude/projects/`), so `/resume`
only sees the ones started in that VM. To carry one over:

```sh
sandbox acme session                      # list: id, last used, directory, first prompt
sandbox acme session copy 3f2a widgets    # one session (id or a unique prefix of it)
sandbox acme session copy --all widgets   # every session
sandbox widgets                           # they're in the agent view
```

Copied sessions land in the agent view (`claude agents`, what `sandbox <project>`
opens) — see [below](#showing-sessions-in-the-agent-view).

**To a VM on another machine**, export to a file and import it there:

```sh
# this Mac
sandbox acme session export 3f2a          # -> claude-session-acme-3f2a1b2c.tar (--all for everything)
scp claude-session-acme-3f2a1b2c.tar other-mac:
# the other Mac
sandbox widgets session import claude-session-acme-3f2a1b2c.tar
```

or in one go over ssh (`-` is stdout/stdin; `zsh -l` so the remote finds
`sandbox` and `limactl` on its PATH):

```sh
sandbox acme session export 3f2a - | ssh other-mac 'zsh -lc "sandbox widgets session import -"'
```

`copy` is exactly that pipe, within one machine. What moves is the transcript
plus its subagent transcripts, `/rewind` history and todos. Files already in the
target are left alone, so importing twice is harmless. The target VM has to
exist; it is started if stopped.

- **Different username on the other side is fine.** Session folders are named
  after the working directory (`/home/igor.linux/workspace` →
  `-home-igor-linux-workspace`). The export records the source VM's `$HOME` and
  the import renames the folders to the target's, so `/resume` still finds them.
- **An import only takes session files.** Anything outside `projects/`,
  `file-history/` and `todos/`, a `..` path, or a link rejects the whole archive.
- **Only the conversation moves.** The code it worked on is still in the source
  VM — push it, or copy `~/workspace/<repo>` over. `/resume` lists sessions by
  working directory, so the repo needs the same path in the target VM.
- **It crosses the project boundary.** A transcript holds every tool output,
  including any token or file content it showed; you're asked to confirm, and an
  export file is written owner-only (`0600`). Delete it once imported.
- Remote-control sessions copy like any other, but become ordinary sessions in
  the target: the claude.ai session stays with the source VM's daemon.

#### Showing sessions in the agent view

The agent view lists the background-session daemon's jobs, not transcripts, so
a transcript that was only copied in doesn't show there. By hand you'd fix that
with `claude --resume`, opening the session and pressing `←`; `import` (and so
`copy`) does the same for every session it brings in, via
`claude --bg --resume <id>` — which sends nothing to the model — and then stops
it again, so 100 imported sessions aren't 100 idle processes (a few hundred MB
each). To do it for sessions already in the VM, or after `--no-register`:

```sh
sandbox widgets session register --all               # every session not in the agent view yet
sandbox widgets session register 3f2a 91bc           # just these
sandbox widgets session register 3f2a --running      # and leave it running idle, like ←
```

Each session is started in the directory it was recorded in — `~/workspace`, a
repo under it, a worktree — with the home directory mapped to this VM's. When
that directory doesn't exist here the session is skipped and named: clone the
repo or re-create the worktree at that path, then run `register` again.
Sessions already in the agent view are left alone, so re-running is safe.

To resume one without the agent view: `sandbox widgets shell`, then
`cd <its directory> && claude --dangerously-skip-permissions --resume <id>` —
`sandbox widgets claude --resume` doesn't work, as that opens `claude agents`.

### Background daemons — remote control

`agents/claude.conf` declares an `agent_daemon`: **Claude Code Remote Control**.
It comes up with the VM, so every sandbox is drivable from claude.ai/code and the
Claude app — under the name `sandbox-<project>` — with no terminal attached to it:

```sh
sandbox acme up                 # the daemon starts with the VM
sandbox acme daemon             # claude   enabled/active   exec claude remote-control ...
sandbox acme daemon logs -f
```

It runs as a **systemd user unit** (`sandbox-claude.service`) with
`loginctl enable-linger` on: it starts at VM boot, survives closing the terminal
you launched from, and restarts if it dies. `ExecStart` is a generated login-shell
wrapper (`~/.config/sandbox/daemon-claude.sh`), so the daemon gets the same PATH,
pinned `GH_TOKEN` and `IS_SANDBOX` an interactive agent gets. Sessions it spawns
start in `~/workspace` with permission prompts off, like the TUI.

It needs the VM's agent **logged in once** (`sandbox acme claude` → `/login`);
before that the unit fails, retries, and gives up after ten attempts — run
`sandbox acme daemon restart` once you're logged in.

Which daemons a project runs is `use_daemon <agent>` in its config, repeatable;
unset means "this project's own agent, if it declares one" and `use_daemon none`
turns them off. `sandbox <project> daemon off` stops and disables one for now —
but `up` puts it back, so record the decision in the config. Existing VMs pick
the unit up on their next start; nothing about the Lima template changes.

> **What this widens.** While the VM runs, anyone who can reach your Claude
> account can start prompt-free sessions in it — and the VM holds this project's
> PATs and GPG signing key. That is the same exposure as leaving a
> `--dangerously-skip-permissions` session open, only unattended. `use_daemon
> none` if you'd rather opt out per project; `sandbox <project> stop` ends it.

### Voice input

Claude Code has a `/voice` command — push-to-talk dictation, streamed to
Anthropic for transcription. It records through **ALSA inside the VM**, and a
Lima VM has no sound hardware at all, so `/voice` reports that no audio device
is available. `sandbox <project> mic on` gives that project's VM a microphone:

```sh
sandbox acme mic on      # attach the Mac's mic; restarts the VM, installs the guest driver
sandbox acme claude      # then, in the agent:  /voice
sandbox acme mic         # status: config, limactl support, VM, guest
sandbox acme mic off     # detach it again
```

Two halves have to line up, and `mic` does both:

- **Host** — Lima's `vz` driver attaches a virtio-sound *capture* stream when
  `audio.microphone` is set. It's opt-in upstream because it makes macOS ask for
  microphone permission on behalf of the process running the VM: the first
  recording raises the prompt, and you grant it to *your terminal*, not to the
  sandbox. The flags go on the instance, not on
  [`lima/claude.yaml`](lima/claude.yaml) — the template is shared by every
  project, and only the ones that asked should be able to listen.
- **Guest** — Ubuntu's cloud image ships no sound drivers. `virtio_snd` is built
  as a module but lives in `linux-modules-extra`, which is versioned per kernel,
  and `arecord` comes from `alsa-utils`. Both are installed on demand rather
  than baked into the template, so VMs created before this existed pick it up,
  and a kernel upgrade inside the VM gets the matching modules on the next start.
  The VM user is also added to the `audio` group: `/dev/snd/*` is `root:audio`,
  and an SSH login gets none of the device ACLs a desktop seat would.
  Last, virtio-sound puts playback and capture on separate devices
  (`pcmC0D0p`, `pcmC0D1c`) while ALSA's `default` opens device 0 for both, so
  `mic` writes an `/etc/asound.conf` that routes `default`'s capture to the
  capture device. One it didn't write is left alone.

The audio device is built when the VM boots, and `limactl` refuses to edit a
running instance — so `mic on`/`mic off` stop the VM, change it, and start it
again (you're asked first, and a VM that was running is put back).

Which projects get a microphone is `use_mic on` in the project config; absent
means off. `mic on` writes it for you, so `up` keeps applying it — including to
a VM that doesn't exist yet, which is then *created* with the mic attached.

> **What this widens.** A sandbox that can hear the room is a wider boundary
> than one that can't: while the VM runs with a mic attached, anything in it can
> open the capture device, not just the agent you meant to dictate to — and with
> a background daemon running, with nobody in the room. It is off unless asked
> for, per project, and `sandbox <project> mic off` takes it away again.

> **Needs Lima v2.3.0 or newer.** `audio.microphone` first shipped in Lima
> v2.3.0; `mic on` checks for it and tells you if your `limactl` is too old
> (`brew upgrade lima`).

> **macOS asks once, for the terminal.** Microphone access is granted to the app
> that runs `limactl` — your terminal — not to the VM. Every other process
> started from that terminal can use the microphone too; revoke it under
> *System Settings → Privacy & Security → Microphone* if you stop using voice.

## Per-project GitHub identities

`sandbox new` generates `projects/<project>.conf` (git-ignored). It's a small
list of `add_identity` calls — see [`projects/example.conf.sample`](projects/example.conf.sample):

```sh
add_identity \
  --github-username my-user \
  --git-name        "My Name" \
  --git-email       me@example.com \
  --token-keychain  acme-my-user

# optional: a second account, used only for repos under one org
add_identity \
  --github-username my-bot \
  --token-keychain  acme-my-bot \
  --org-scope       github.com/some-org
```

- The **first identity is primary**: default git commit identity, active `gh`
  account, and owner of the VM's GPG signing key.
- Extra identities with `--org-scope <host>/<org>` route those orgs to a
  **different token** (longest `host/org` prefix wins; everything else uses the
  primary). Routing is a small git credential helper, with `gh` as fallback. The
  helper only answers `https://` requests, so a token is never handed to a
  cleartext remote. **Routing is convenience, not containment**: every identity's
  token is present in the VM and readable by anything running there — scope your
  PATs, don't rely on the routing to separate them.
- **Tokens are Keychain-only**: `--token-keychain <name>` references an item you
  store with `sandbox secret set <name>` (the wizard does this). Tokens are read
  on the host and piped into the VM over SSH — never written to the repo, and
  never passed as command-line arguments (`security` prompts for them, so they
  don't show up in `ps`).
- `sandbox <project> auth` re-applies after editing a config or rotating a token.
  It **wipes the VM's existing `gh` login and credential file first**, so an
  identity you removed from the config — or a token you rotated — stops working
  inside the VM instead of lingering.
- **Replacing a token** (it expired, or you're rotating it): `sandbox <project>
  secret`. It looks the Keychain name up in the config, so you don't have to
  remember it. Pass a GitHub username or Keychain name to choose an identity, or
  pick one from a list if the project has several. Then it stores the new value
  (`security` prompts for it, so it never goes on the command line), runs `auth`
  and `audit`, and names any other project whose config uses the same Keychain
  item, since those projects need their own `auth`. The config file doesn't
  change. If the VM doesn't exist yet, the token is applied by the next `up`.
- `projects/*.conf` is **executed as shell code** (it's a tiny shell DSL). The
  launcher refuses to read one that isn't owned by you or that is group/world
  writable; keep them `chmod 600`, as `sandbox new` writes them.

## GPG commit signing

`sandbox new` (and `sandbox <project> keys`) set up, per VM, a passphraseless
**GPG key** for the primary account's **commit signing** — every commit and tag
is signed automatically (`commit.gpgsign true`, `gpg.format openpgp`).

If your token carries the "GPG keys" permission, the key is uploaded to GitHub
automatically; the launcher then makes a signed test commit and confirms, via the
same token, that the key is registered on your account. Otherwise it prints the
ASCII-armored key with the URL to add it manually. Keys are per-project and
independently revocable.

The key **expires after a year**, deliberately. It has no passphrase (commits must
sign unattended) and it lives in a VM whose agent runs with
`--dangerously-skip-permissions`, so assume it can be copied out: the expiry caps
how long a stolen key could keep producing *Verified* commits in your name.
Re-running `sandbox <project> keys` renews the existing key in place — it doesn't
pile up new ones — and prints the expiry date. Renewal also *replaces* the copy
stored on GitHub: GitHub matches keys by fingerprint and silently keeps the old
expiry if you just re-upload, so the launcher deletes the stored key and adds the
renewed one. That's safe for history — per GitHub's docs, commits already
verified stay verified after a public key is removed — but it does need a token
with **GPG keys** write permission; without one you're told exactly that, and
given the key to paste in manually.

If a VM is ever compromised, revoke the key on GitHub; deleting the VM alone
doesn't invalidate it.

Push/pull uses the fine-grained PAT over HTTPS (via the git credential helper), so
no SSH authentication key is created — nothing about the sandbox grants git access
beyond that project's token.

The primary identity needs a `--git-email` that is **verified on the GitHub
account** for signatures to show as *Verified*.

To change the email later, use `sandbox <project> set-email <email>` — it updates
the project config and re-runs the key setup, which generates a fresh GPG key bound
to the new email and re-points `user.signingkey` at it (so signing keeps working).
Upload the new key (automatic if your token allows, else the printed URL), and make
sure the new email is verified on GitHub for the *Verified* badge.

## Work in the VM from your IDE

Each VM is an SSH host, so any IDE's remote-dev mode can edit, run, and debug the
code **inside** the VM (where all the toolchains are). One-time host setup — make
the VMs visible to `ssh` and your IDE:

```sh
# add to ~/.ssh/config (once):
Include ~/.lima/*/ssh.config
```

That exposes each VM as `lima-ai-sandbox-<project>`. Then:

- **VS Code / Cursor** — `sandbox <project> code` opens Remote-SSH straight into
  `~/workspace` in the VM. (Or: *Remote-SSH: Connect to Host…* → `lima-ai-sandbox-<project>`.)
- **JetBrains (GoLand/CLion/…)** — *Remote Development → SSH* → host
  `lima-ai-sandbox-<project>` → choose the IDE backend → open `~/workspace`.

Running services: when a process listens on a port in the VM, VS Code auto-forwards
it to `localhost`. Otherwise tunnel it yourself — `ssh -L 8080:localhost:8080
lima-ai-sandbox-<project>` — or add `portForwards` to `lima/claude.yaml`.

> Toolchains live at fixed paths — Go `/usr/local/go`, Nim `/opt/nim`, Rust
> `$HOME/.cargo` — in case an IDE's SDK auto-detect needs them pointed out.

## GUI apps

`sandbox <project>` and `sandbox <project> shell` connect over SSH with X11
forwarding on, so a GUI app started in the VM opens as a window on your Mac.
The one-time host setup is [XQuartz](https://www.xquartz.org):

```sh
brew install --cask xquartz     # then log out and back in
```

Test it:

```sh
sandbox acme shell
echo $DISPLAY                          # expect localhost:10.0
sudo apt-get install -y x11-apps       # in the VM, once
xclock                                 # a window on your Mac
```

Empty `$DISPLAY` in the VM means no X server was found on the Mac — check
`echo $DISPLAY` there too; it's set only after XQuartz has been installed *and*
you've logged out and back in.

No GPU is passed through, so this is software rendering: fine for widgets,
browsers and Electron, useless for 3D. If a test suite just needs *a* display
rather than one you can see, skip the Mac entirely and use a virtual one in
the VM — `sudo apt-get install -y xvfb`, then `xvfb-run -a npm test`. For a full
desktop instead of single windows, install `xfce4` + `tigervnc-standalone-server`
in the VM and point macOS Screen Sharing at `vnc://localhost:5901`.

> Why not `limactl shell`: it can't request X11 forwarding, and it holds a shared
> master connection that a manual `ssh -Y` silently rides — inheriting the
> master's lack of forwarding, so `-Y` appears to work while `$DISPLAY` stays
> empty. The launcher opens its own connection (`ControlPath=none`) instead.

## Moving files in and out

There are no host mounts. Each VM is an SSH host (see the IDE section above for the
one-time `~/.ssh/config` include), so use the tools you already have:

```sh
scp lima-ai-sandbox-acme:workspace/out/report.md .       # pull a file
scp notes.md lima-ai-sandbox-acme:workspace/             # push a file
rsync -av lima-ai-sandbox-acme:workspace/out/ ./out/     # pull a tree
```

For code, prefer `git` — that's what the per-project identity and signing key are
for. For editing, point your IDE at the VM over Remote-SSH rather than copying
files back and forth.

This is deliberate. Earlier versions had `mount` (Mutagen sync) and `obsidian`
(live virtiofs mount) subcommands; they were removed. A writable host directory is
the one thing that turns a compromised agent — which runs with
`--dangerously-skip-permissions` — into a compromised host, and no amount of
path vetting makes that a boundary worth maintaining. Pulling files over SSH when
you need them keeps the VM one-directional and the launcher small.

## Toolchains (baked in by provisioning)

| Tool | Location | Notes |
|------|----------|-------|
| Go   | `/usr/local/go`, pinned version | `GOPATH=$HOME/go` |
| Rust | `$HOME/.cargo` | `cargo install` works without sudo |
| Nim + Nimble | `/opt/nim`, built from source | pkgs in `$HOME/.nimble` |
| Nix  | multi-user, flakes on | systemd-managed daemon |
| Node 22, gh, ripgrep, build-essential, … | apt | truecolor enabled |

Coding agents are **not** in this table — they're installed per-VM on first use
from [`agents/`](agents/), so they reach existing VMs too.

Provisioning is **pinned and verified**: Go, Nim and `rustup-init` are downloaded
at an exact version and checked against a SHA-256 recorded in `lima/claude.yaml`;
`gh` and Node come from signed apt repos (no `curl | bash` of a setup script);
the Nix installer is pinned to a release tag. Version bumps are a deliberate edit
— the header comment in `lima/claude.yaml` lists where each published checksum
comes from.

The VM is mutable — `apt install` / `nix profile install` anything ad-hoc and it
persists. Edit `lima/claude.yaml` to change the baseline for *future* VMs.

## Keeping a VM's GitHub access narrow

A VM should hold a **fine-grained PAT** (bound to one owner, explicit repos and
permissions) — never an OAuth token (`gh auth login` via browser), which carries
your whole account.

```sh
sandbox <project> audit    # what credential does this VM actually hold?
```

It reports each configured Keychain token's kind (`fine-grained` / `classic` /
`oauth`, flagged `[WIDE]` if broader than fine-grained) and, for a running VM,
the live `gh` token, its OAuth scopes, git identity and credential routing.
`sandbox <project> auth` prints the same warning when it injects a wide token.

Token prefixes: `github_pat_` fine-grained · `ghp_` classic (account-wide,
scope-based) · `gho_`/`ghu_` OAuth (full account).

`auth` also **pins `GH_TOKEN`** to the project's PAT (single-identity projects
only, so multi-account projects stay switchable). The env var outranks whatever
`gh auth login` stores, so an accidental browser login can't take over — gh
refuses it outright:

> The value of the GH_TOKEN environment variable is being used for authentication.

Caveat: the agent has passwordless sudo inside the VM, so this guards against
accidents and drift, not a determined process. The real cap on blast radius is
the token's own permissions — keep the Keychain items fine-grained.

## Isolation & security

The agent inside a VM runs with `--dangerously-skip-permissions`, so treat the VM
as untrusted and the boundary as the thing doing the work.

- Each project is a **separate VM** — a real boundary between projects and their
  secrets. **No host directories are mounted**; the host filesystem
  isn't visible inside. Move code via `git`. Host SSH keys aren't trusted into the
  VM. **Nothing** is shared back the other way: there are no host mounts at all,
  so a compromised agent has no path to your files. Move things over SSH.
- **This is a filesystem boundary, not a network one.** The VM has unrestricted
  egress: the internet, your LAN, anything your **VPN** routes (that's the flip
  side of "networking survives VPNs" — corporate internal services are reachable
  from inside), and the host itself via `host.lima.internal`. Lima also forwards
  ports the guest binds onto the host's loopback. If you need the agent kept off
  a network, this tool doesn't do that — put the VM behind a firewall you control.
- **Egress goes through Apple's vmnet NAT (`vzNAT`)**, not Lima's user-mode
  network, which stalls once a few TCP dials are left half-open — routine for P2P
  nodes dialling unreachable peers. Existing VMs are switched on their next start.
  If a VPN client on the Mac refuses to route vmnet traffic, that's the reason.
- **Tokens** sit in the macOS **Keychain** on the host and are injected into the
  VM at auth time; they are never passed as command-line arguments. Note that the
  Keychain protects them from *other users and from theft of a powered-off Mac* —
  not from you: any process running as your user can call `security` and read
  them back without a prompt, the same as it could read `~/.lima`.
- **Secrets inside the VM are plaintext-at-rest** in the VM disk image at
  `~/.lima/ai-sandbox-<project>/` — the `gh` token (`~/.config/gh`), the git
  credentials file, the GPG signing key, and each agent's own login
  (`~/.claude`, `~/.local/share/opencode/auth.json`). That disk is protected by:
  - **FileVault** (whole-disk encryption at rest) — safe if the Mac is off/stolen;
  - **unix permissions** (`~/.lima` is `0700`) — other local users can't read it.

  But **anything running as your macOS user (or root) while you're logged in can
  read them** — the VM is not an extra vault beyond your home directory. Use
  **fine-grained, least-privilege PATs** per project (Contents + PRs, plus GPG
  keys if you want signing-key auto-upload) so a leak is contained and
  individually revocable.
- **X11 forwarding is trusted** (`ssh -Y`). X clients in the VM can read input
  and other windows on your Mac's X server, so it is a small hole in the
  boundary — limited to XQuartz, and only while you're connected, but real. It's
  requested only when the Mac has `DISPLAY` set: no XQuartz, nothing forwarded.
  Untrusted forwarding (`-X`) closes it but breaks enough toolkits that it isn't
  the default; change `vm_login` in `sandbox` if you'd rather have it.
- Resources capped per VM (4 CPUs / 8 GiB / 60 GiB — edit `lima/claude.yaml`).
  Stop idle VMs.

If a VM is compromised, the blast radius is: that project's PATs (revoke them),
its GPG signing key (revoke it on GitHub — it outlives the VM), and anything
reachable from your network. Destroying the VM does not cover the first two.

## License

[Apache License 2.0](LICENSE).
