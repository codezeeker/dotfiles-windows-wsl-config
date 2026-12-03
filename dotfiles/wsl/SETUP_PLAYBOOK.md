# Windows + WSL Ubuntu Setup Playbook

This playbook recreates the working terminal environment on another Windows desktop with Ubuntu on WSL. It covers the base packages, Zsh, the Windows Alacritty config, fonts, and the main install commands used in the current setup.

## What this sets up

- Ubuntu on WSL with Zsh as the default shell.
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
  maven \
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

If you have a shell config from another machine, back up your existing `~/.zshrc` before installing it. Configure your prompt, plugins, and `zoxide` initialization separately.

If WSL still opens Bash, shut it down from Windows and reopen:

```powershell
wsl --shutdown
```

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

This contains AWS CLI, Terraform, kubectl, k9s, Powerlevel10k, and related commands.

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
