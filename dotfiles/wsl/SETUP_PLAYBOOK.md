# Windows + WSL Ubuntu Setup Playbook

This playbook recreates the working terminal environment on another Windows desktop with Ubuntu on WSL. It covers the base packages, Zsh, the Windows Alacritty config, fonts, and the main install commands used in the current setup.

## What this sets up

- Ubuntu on WSL with Zsh as the default shell.
- SDKMAN! for managing Java versions in WSL.
- `eza` and `zoxide`, with optional shell customisation, history search, and plugins.
- Alacritty on Windows launching directly into Ubuntu home.
- `xterm` as an optional lightweight GUI terminal inside WSL.
- MesloLGS Nerd Font for icons and prompt rendering.
- An example update alias and references for optional installs.

The repository currently does not include a `.zshrc`; the shell steps below install Zsh and set it as the default, but do not install prompt or plugin configuration.

## Repo structure

```text
dotfiles/
  wsl/
    alacritty.yml
    pending_installs.md
    productivity_tools.md
    SETUP_PLAYBOOK.md
  powershell-powerup/
    minimal-blue-prompt.md
    neovim-setup.md
    setup-checklist.md
    tools-manual.md
    windows-pshell.md
```

## 1. Clone this repo

Run in WSL Ubuntu:

```bash
cd ~
git clone https://github.com/codezeeker/dotfiles-windows-wsl-config.git
cd dotfiles-windows-wsl-config
```

## 2. Install base packages in Ubuntu

```bash
sudo apt update && sudo apt install -y \
  zsh \
  bat \
  gnupg \
  groovy \
  lynx \
  neovim \
  pipx \
  tmux \
  tree \
  wget \
  zoxide \
  zsh-autosuggestions \
  zsh-syntax-highlighting \
  python3-pip \
  python3-dev \
  curl \
  unzip \
  git
```

## 3. Install Python 3.11 for pipx tools that require it

Ubuntu 22.04 ships with Python 3.10, but some tools need Python 3.11.

```bash
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update
sudo apt install -y python3.11 python3.11-venv python3.11-dev
```

## 4. Install eza from its repo

```bash
sudo apt install -y gpg
sudo mkdir -p /etc/apt/keyrings
wget -qO- https://raw.githubusercontent.com/eza-community/eza/main/deb.asc | sudo gpg --dearmor -o /etc/apt/keyrings/gierens.gpg
echo "deb [signed-by=/etc/apt/keyrings/gierens.gpg] http://deb.gierens.de stable main" | sudo tee /etc/apt/sources.list.d/gierens.list
sudo chmod 644 /etc/apt/keyrings/gierens.gpg /etc/apt/sources.list.d/gierens.list
sudo apt update && sudo apt install -y eza
```

## 5. Install Node, npm, Rust, and cargo

### Node + npm via nvm

Use nvm as the only Node.js version manager; do not install Node.js or npm separately with `apt`. npm is bundled with the Node.js version selected by nvm.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
nvm install --lts
nvm use --lts
nvm alias default 'lts/*'
node --version
npm --version
```

### Rust + cargo

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
rustc --version
cargo --version
```

## 6. Set Zsh as default shell

```bash
chsh -s "$(which zsh)"
```

There is no `.zshrc` in this repository to copy. Create or edit `~/.zshrc` and ensure it loads nvm so Node.js/npm are available in Zsh:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
```

Then start Zsh:

```bash
exec zsh
```

If you have a shell config from another machine, back up your existing `~/.zshrc` before installing it. Configure your prompt, plugins, and `zoxide` initialization separately. For an optional shell framework, see [Oh My Zsh](pending_installs.md#10-oh-my-zsh-optional-zsh-framework) before installing Powerlevel10k.

If WSL still opens Bash, shut it down from Windows and reopen:

```powershell
wsl --shutdown
```

## 6a. Install SDKMAN! for Java

SDKMAN! manages multiple Java distributions and versions, much like nvm manages Node.js. It can switch versions for the current shell or set a default for new shells; it also supports other JVM tools. Install it inside WSL after any optional Oh My Zsh setup, which can replace `~/.zshrc`.

In the WSL Zsh shell, install the prerequisites and follow the [official installation guide](https://sdkman.io/install/):

```bash
sudo apt update && sudo apt install -y curl zip unzip
(set -o pipefail; curl -fsSL "https://get.sdkman.io" | bash)
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk version
```

The installer normally adds initialization to the shell configuration. If `sdk` is unavailable in a new Zsh shell, ensure this is at the end of `~/.zshrc`:

```bash
export SDKMAN_DIR="$HOME/.sdkman"
[[ -s "$SDKMAN_DIR/bin/sdkman-init.sh" ]] && source "$SDKMAN_DIR/bin/sdkman-init.sh"
```

List available Java distributions and install the default:

```bash
sdk list java
sdk install java
sdk current java
java -version
```

To install or switch to a specific distribution, replace `<identifier>` with an exact identifier from `sdk list java`:

```text
sdk install java <identifier>
sdk use java <identifier>
sdk default java <identifier>
```

`use` affects the current shell; `default` applies to subsequent shells. For a project-specific version, use an existing `.sdkmanrc` or run `sdk env init` in the project directory to create one. Edit it as needed, then run `sdk env` to activate it in the current shell. See the [SDKMAN! usage guide](https://sdkman.io/usage/) for details.

SDKMAN! in WSL installs Linux JDKs for WSL; it does not install or switch the Java used by native Windows PowerShell.

## 6b. Optional: Gradle or Maven

Use the build tool required by each project; neither is needed for the base setup. Gradle projects often include `gradlew`, while Maven projects may include `mvnw`. Prefer the project's wrapper: it uses the version configured by the project and can download it on first use. Both need a compatible JDK; check the project's requirements.

From the project directory, use the relevant wrapper if present. For Gradle:

```bash
./gradlew --version
```

For Maven:

```bash
./mvnw --version
```

If there is no wrapper and you need a standalone tool, first check whether it is already installed with `command -v gradle` or `command -v mvn`, then check its version with `gradle --version` or `mvn --version`.

If needed, install Gradle using SDKMAN! in WSL:

```bash
sdk list gradle
sdk install gradle
```

Or install Maven:

```bash
sdk list maven
sdk install maven
```

For a project that requires a particular version, use `sdk install gradle <version>` or `sdk install maven <version>` with a version from the corresponding list. Verify with `gradle --version` or `mvn --version`. If another installation is already on `PATH`, check which executable is selected before installing another.

## 7. Verify shell setup

```bash
echo $0
which zsh
zsh --version
nvm current
node --version
npm --version
cd ~
ls
eza
```

Commands such as `lt2` and `z` require matching aliases or shell initialization, which are not included in this repository.

## 8. Install MesloLGS Nerd Font on Windows

Run in Windows PowerShell:

```powershell
New-Item -ItemType Directory -Path "$env:USERPROFILE\Downloads\MesloLGS" -Force
cd "$env:USERPROFILE\Downloads\MesloLGS"
Invoke-WebRequest -Uri "https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Regular.ttf" -OutFile "MesloLGS NF Regular.ttf"
Invoke-WebRequest -Uri "https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold.ttf" -OutFile "MesloLGS NF Bold.ttf"
Invoke-WebRequest -Uri "https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Italic.ttf" -OutFile "MesloLGS NF Italic.ttf"
Invoke-WebRequest -Uri "https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold%20Italic.ttf" -OutFile "MesloLGS NF Bold Italic.ttf"
explorer .
```

Open each `.ttf` file and click **Install**.

## 9. Configure Alacritty on Windows

The supplied `dotfiles/wsl/alacritty.yml` is a YAML config for Alacritty 0.11. Run PowerShell from the repository root (or replace `.` with the full path to your checkout):

```powershell
New-Item -ItemType Directory -Path "$env:APPDATA\alacritty" -Force
Copy-Item ".\dotfiles\wsl\alacritty.yml" "$env:APPDATA\alacritty\alacritty.yml" -Force
```

The config starts `wsl.exe` in the Ubuntu distribution and home directory, selects MesloLGS NF, and sets the terminal colors and copy/paste keys. Optional initial window dimensions can be added under `window`:

```yaml
  dimensions:
    columns: 120
    lines: 40
```

Omit `dimensions` to let Alacritty choose the launch size.

## 10. Test Alacritty

Open Alacritty and confirm:

- It opens directly into Ubuntu instead of PowerShell.
- It starts in `~` instead of `C:\Windows\System32`.
- Icons in `eza` render correctly.

If your own Zsh prompt config includes the prompt shown in the setup screenshots, check that its symbol, directory context, and Git branch render correctly. The prompt config itself is not included in this repository.

## 10a. Optional: use xterm inside WSL

Use this as a secondary, lightweight terminal when needed. It is separate from native Windows Alacritty and requires WSLg or another working X server.

```bash
sudo apt install -y xterm
xterm &
```

For an X server that requires indirect GL, launch it with:

```bash
LIBGL_ALWAYS_INDIRECT=1 xterm &
```

To customize xterm, create or edit `~/.Xresources`:

```text
xterm*background: #011423
xterm*foreground: #CBE0F0
xterm*faceName: MesloLGS NF
xterm*faceSize: 14
xterm*scrollBar: true
xterm*saveLines: 10000
```

Apply the settings with `xrdb -merge ~/.Xresources`, then launch `xterm` again.

## 11. Optional productivity installs

See the included reference file:

```text
dotfiles/wsl/productivity_tools.md
```

Recommended first installs:

```bash
pipx install httpie
cargo install ripgrep bottom du-dust
```

## 12. Optional pending tools

See the included reference file:

```text
dotfiles/wsl/pending_installs.md
```

This contains AWS CLI, Terraform, kubectl, k9s, optional Oh My Zsh and Powerlevel10k, and related commands.

### Additional optional CLI tools

Install only what you need in WSL. Check first with `command -v <tool>` (replace `<tool>` with the command name); the guides describe packages, not what is currently installed on your machine.

`wget` and `curl` download or transfer data, and `tmux` manages terminal sessions; all three are already in the base package list. The pending installs guide already covers [kubectl](pending_installs.md#2-kubectl-kubernetes-cli), for Kubernetes commands, and [k9s](pending_installs.md#4-k9s-kubernetes-tui), for browsing clusters in a terminal.

| Tool | Use | Optional Ubuntu installation |
|---|---|---|
| `jq` | Filter and transform JSON | `sudo apt install jq` |
| `psql` | Query PostgreSQL databases | `sudo apt install postgresql-client` |
| `gh` | Work with GitHub issues, pull requests, and repositories | `sudo apt install gh` |

Run `sudo apt update` first if package indexes are stale. Verify the selected tool with `jq --version`, `psql --version`, or `gh --version`. Ubuntu repository versions may lag upstream.

**Azure CLI (`az`):** Manage Azure resources. Follow Microsoft's [Ubuntu apt installation](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux?pivots=apt) to configure its repository and install `azure-cli`, then run `az version`.

**SQL Server tools (`sqlcmd` and `bcp`):** Run SQL scripts or bulk import/export SQL Server data. Follow Microsoft's [Ubuntu instructions](https://learn.microsoft.com/en-us/sql/linux/install-upgrade/setup-tools?view=sql-server-ver17#ubuntu) for the Microsoft repository and `mssql-tools18`. Add `/opt/mssql-tools18/bin` to your Zsh `PATH` if needed, then check `sqlcmd -?` and `bcp -v`. These are SQL Server tools, separate from PostgreSQL's `psql`.

**lazygit:** Browse and manage Git changes in a terminal UI. Review the [upstream installer](https://github.com/jesseduffield/lazygit/blob/HEAD/install.sh), then run:

```bash
(set -o pipefail; curl -fsSL https://raw.githubusercontent.com/jesseduffield/lazygit/HEAD/install.sh | sh)
```

The installer uses `~/.local/bin`; add it to your `PATH` if needed, then verify with `lazygit --version`.

**pnpm:** Manage Node.js packages and workspaces. After enabling the desired nvm-managed Node.js version, install with `npm install -g pnpm@latest` and verify with `pnpm --version`. Use the version required by the project; npm global packages may need reinstalling when switching Node versions.

**snap:** Install and manage Snap packages. It is optional and runs inside WSL, not native Windows. Check `snap version` and `ps -p 1 -o comm=`; Snap requires systemd. If needed, follow Microsoft's [WSL systemd setup](https://learn.microsoft.com/en-us/windows/wsl/systemd), then install `snapd` with `sudo apt install snapd` and verify `snap version`. Enabling systemd may require `wsl --shutdown`, which stops all WSL distributions.

## 13. Back up the new machine immediately

Once the second machine is working, create a dated backup:

```bash
cp ~/.zshrc ~/.zshrc.bak.$(date +%Y%m%d_%H%M%S)
mkdir -p ~/dotfiles_local_backup
cp ~/.zshrc ~/dotfiles_local_backup/
cp ~/.zhistory ~/dotfiles_local_backup/ 2>/dev/null
cp -r ~/.ssh ~/dotfiles_local_backup/ 2>/dev/null
cp -r ~/.aws ~/dotfiles_local_backup/ 2>/dev/null
```

## 14. Suggested future improvement

A stronger long-term setup would add the shell config to this repository and symlink live config files into the right locations, so changes are versioned automatically.
