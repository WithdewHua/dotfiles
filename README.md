## WithdewHua's Dotfiles

## Intro

- Personal dotfiles for macOS/Linux, with partial Windows support;
- Managed by [chezmoi](https://github.com/twpayne/chezmoi)

## Usage

### Installation

macOS/Linux:

```bash
bash <(curl -fsLS chezmoi.io/get) -b /usr/local/bin -- init --apply --verbose WithdewHua
```

Windows (see [Windows](#windows) for the prerequisites):

```powershell
winget install --id twpayne.chezmoi --exact
chezmoi init --apply --verbose WithdewHua
```

### Update

```bash
chezmoi update
```

## What a machine manages

`chezmoi init` shows one multi-select listing the GPG-encrypted personal files; toggle
the ones this machine should take. The list is the target paths, so selecting
`.ssh/config` and nothing else leaves the machine's `.claude` and opencode settings
untouched. The answer is stored as `personal` in the `data` section of
`~/.config/chezmoi/chezmoi.yaml`; change it there (or re-run `chezmoi init`) and run
`chezmoi apply` to move the machine elsewhere.

| Choice | Deploys |
| --- | --- |
| `.pi/agent/models.json` | Pi's gateway API keys — needed for Pi to reach a provider |
| `.ssh/config` | the SSH host list — private keys are never managed (Bitwarden); the `.pub` files come from its agent |
| `.claude` | `~/.claude/settings.json` and the statusline — replaces its Claude settings |
| `.config/opencode` | `~/.config/opencode/opencode.json` — only when opencode is installed |

Nothing selected needs no GPG at all, and `gpg-agent.conf` is always managed because it
holds no secrets. A config without `personal` manages none of the files above.

`.ssh/config` is an encrypted *template*, so each `IdentityAgent` line names the agent the
machine actually has: Bitwarden's Unix socket on macOS/Linux (a GUI-launched ssh inherits
launchd's own `SSH_AUTH_SOCK`, so the path is pinned rather than left to the environment),
and OpenSSH's named pipe on Windows, where the `OpenSSH Authentication Agent` service has
to be disabled for Bitwarden to own it. Edit it with `chezmoi edit .ssh/config`; re-adding
it with `chezmoi re-add` would store the rendered text and drop the per-OS condition.

## Windows

Windows is a partial target: Neovim, Pi, GnuPG, Git, and the Python formatting configs
are managed there (see [What a machine manages](#what-a-machine-manages)). The zsh, tmux,
terminal emulator, and vim files are skipped by `chezmoi apply` — see `.chezmoiignore`.

### Prerequisites

1. From `providers` up, install GnuPG and import the private key. It has to exist
   before the first apply, because the encrypted files are decrypted during that same
   run:

   ```powershell
   winget install --id GnuPG.GnuPG --exact
   gpg --import private-key.asc
   ```

   If `gpg --version` still fails afterwards, add `C:\Program Files (x86)\GnuPG\bin`
   to PATH. chezmoi falls back to that directory on its own, but nothing else does.

2. Install Pi, so its config directory exists and can be managed:

   ```powershell
   powershell -c "irm https://pi.dev/install.ps1 | iex"
   ```

3. Install chezmoi, then init. In the "Personal, GPG-encrypted files to manage here"
   multi-select keep `.pi/agent/models.json` and `.ssh/config`, and leave `.claude` and
   `.config/opencode` off unless this machine should take them (see
   [What a machine manages](#what-a-machine-manages)).

   ```powershell
   winget install --id twpayne.chezmoi --exact
   chezmoi init --apply --verbose WithdewHua
   ```

4. Open a new terminal so `XDG_CONFIG_HOME` takes effect, then start `nvim` and let
   lazy.nvim install the plugins.

### What the Windows apply does

- `run_once_before_10-install-packages-windows.ps1` installs Git, Neovim, GnuPG,
  ripgrep, and fd through winget, plus node, uv, jq, bat, fzf, and zoxide when
  `install_more_packages` is enabled. Already installed packages are skipped.
- `run_once_before_00-configure-windows-env.ps1` sets `XDG_CONFIG_HOME` to `~/.config`,
  because Neovim on Windows otherwise reads `%LOCALAPPDATA%\nvim`.
- `run_onchange_after_90-install-pi-packages.ps1` installs and patches the Pi packages
  from `~/.pi/agent/settings.json`, the same pipeline the macOS/Linux apply runs.
- `run_after_96-export-ssh-pubkeys.ps1` writes the `~/.ssh/*.pub` files the SSH config
  names, from the Bitwarden agent, so this machine can pick the right key out of it.

## Managed

### ZSH

### Git

### Vim/Neovim

- `~/.config/nvim` (LazyVim)

### Pi

- `~/.pi/agent` settings, extensions, and patch scripts
- Package install/patch pipeline: `90-install-pi-packages.{sh,ps1}`

### Tmux

### Terminal emulators

- `Alacritty`
- `WezTerm`

### Python related

- `pip`
- `black`
- `isort`
- `flake8`

### SSH

- `~/.ssh/config` (encrypted). Private keys live in Bitwarden, not here.
- `~/.ssh/*.pub` are exported from the agent by
  `run_after_96-export-ssh-pubkeys.{sh,ps1}`: one `<name>.pub` per key the agent lists,
  named after the key's comment minus a trailing `(…)` (`bw(root)` becomes `bw.pub`).
  `IdentityFile` plus `IdentitiesOnly` needs the public half on disk to tell ssh which
  agent key a host wants, so these files are generated rather than committed. The script
  runs on every apply, rewrites only keys whose blob changed, and never deletes — after
  rotating a key in Bitwarden the new blob simply overwrites the old file.
  It asks Bitwarden's agent only: the agent comes from the `IdentityAgent` this config
  pins rather than from `SSH_AUTH_SOCK` (a GUI-launched ssh sees launchd's socket instead),
  and on Windows it skips while the `OpenSSH Authentication Agent` service owns the pipe.
  An OS agent's own keys are therefore never written out; `SSH_PUBKEYS_FORCE=1` overrides
  that for a machine that keeps its keys somewhere else, and `SSH_PUBKEYS_SKIP=1` leaves
  one apply alone when the vault is locked and you would rather not answer its prompt.

### GnuPG

- `gpg-agent.conf` — `~/.gnupg` on macOS/Linux, `%APPDATA%\gnupg` on Windows


