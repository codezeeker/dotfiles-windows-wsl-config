# Windows PowerShell Developer Terminal Setup

This guide documents the Windows PowerShell 7 setup shown in the reference screenshots: Windows Terminal, Oh My Posh with a compact blue prompt, PSReadLine history suggestions, mise-managed Java/Groovy/fzf, Git for Windows utilities, and modern CLI tools. It is documentation only; review paths, versions, and SSH choices for your own machine before applying any commands.

Related references: [setup checklist](setup-checklist.md), [minimal blue prompt](minimal-blue-prompt.md), [PowerShell tools manual](tools-manual.md), and [Neovim setup](neovim-setup.md).

Use **PowerShell 7** in **Windows Terminal** for the commands and profile below. This is separate from the existing Alacritty config, which launches WSL Ubuntu.

## 1. Install PowerShell, Windows Terminal, and CLI tools

Open PowerShell or Windows Terminal and run:

```powershell
$packages = @(
    'Microsoft.PowerShell',
    'Microsoft.WindowsTerminal',
    'Git.Git',
    'GnuPG.Gpg4win',
    'JanDeDobbeleer.OhMyPosh',
    'jdx.mise',
    'BurntSushi.ripgrep.MSVC',
    'sharkdp.fd',
    'sharkdp.bat',
    'eza-community.eza',
    'ajeetdsouza.zoxide',
    'Neovim.Neovim',
    'charmbracelet.glow',
    'Clement.bottom',
    'bootandy.dust',
    'JernejSimoncic.Wget',
    'Python.Python.3.12',
    'CoreyButler.NVMforWindows',
    'Rustlang.Rustup'
)

foreach ($id in $packages) {
    winget install --id $id --exact --source winget `
        --accept-source-agreements --accept-package-agreements
}
```

Review any Winget errors; an installer may require administrator approval. Close and reopen the terminal after installation so its `PATH` picks up the new commands. Select PowerShell 7 as the default Windows Terminal profile if desired. Check that PowerShell 7 is running with:

```powershell
$PSVersionTable.PSVersion
```

### Install Node.js and npm through nvm-windows

Do not install Node.js or npm as separate Winget packages. nvm-windows manages Node.js versions and provides the matching npm with each version. If Node.js is already installed outside nvm-windows, uninstall it first to avoid `PATH` conflicts.

Open **PowerShell as Administrator** and run:

```powershell
nvm install lts
nvm use lts
nvm current
node --version
npm --version
```

Use the nvm-managed `npm` to install npm packages. Global npm packages are associated with the active Node.js version, so reinstall them when switching versions.

The reference setup kept Node.js 21.7.3 for compatibility and also installed Node.js 24 LTS:

```powershell
nvm install 21.7.3
nvm use 21.7.3
node --version
npm --version

nvm install 24
nvm use 24
node --version
npm --version
```

Node.js 21 is end-of-life and no longer receives security updates; use it only when a project specifically requires it. Prefer a supported release for new work.

### Manage native Java and Groovy with mise

The reference machine uses mise for fzf, Groovy, and Java. After installing mise, open a new PowerShell tab and select the tools you need:

```powershell
mise --version
mise use --global java@temurin-25
mise use --global groovy@latest
mise exec -- java -version
mise exec -- javac -version
mise exec -- groovy --version
```

Once the profile is configured and a new prompt has appeared, check `java -version`, `javac -version`, `groovy --version`, and `$env:JAVA_HOME`. These selections are stored in `$HOME\.config\mise\config.toml`; a project can override them. The reference machine's global config was:

```toml
[tools]
fzf = "latest"
groovy = "latest"
java = "temurin-25"
```

`latest` and major-version selections are not exact pins. Review a project's mise configuration before trusting or executing it. Keep Node.js under nvm-windows to avoid competing version managers on `PATH`.

### Manage Java versions with SDKMAN! in WSL

Like nvm for Node.js, SDKMAN! lets you install and switch between Java distributions and versions. SDKMAN! does not run natively in PowerShell; its Windows options include WSL and Git Bash with additional tooling.

From PowerShell, open the Ubuntu WSL shell:

```powershell
wsl -d Ubuntu
```

Inside WSL, follow the [SDKMAN! installation and Java usage steps](../wsl/SETUP_PLAYBOOK.md#6a-install-sdkman-for-java). Use `sdk list java`, `sdk install java`, `sdk use java <identifier>`, and `sdk default java <identifier>` there; the identifier comes from `sdk list java`. Type `exit` to return to PowerShell.

WSL's SDKMAN! manages Linux JDKs only. It does not change `java`, `JAVA_HOME`, or Java versions in native PowerShell; Windows Java requires a separate Windows JDK installation and configuration.

### Optional: Gradle or Maven

Install only the build tool your project needs. Prefer its wrapper, which uses the project's configured version and can download it on first use. From the project directory in PowerShell, use the relevant wrapper if present. For Gradle:

```powershell
.\gradlew.bat --version
```

For Maven:

```powershell
.\mvnw.cmd --version
```

Both require a compatible Windows JDK; check the project's requirements. If a standalone tool is needed, check for it with `Get-Command gradle` or `Get-Command mvn`, and check its version with `gradle --version` or `mvn --version`.

If the needed tool is missing, install [Scoop](https://scoop.sh/) using its instructions, then install Gradle:

```powershell
scoop install main/gradle
```

Or install Maven:

```powershell
scoop install main/maven
```

Open a new PowerShell session if needed, then verify with `gradle --version` or `mvn --version`. Check the project's required version before using a standalone install; see the [Gradle](https://docs.gradle.org/current/userguide/installation.html) and [Maven](https://maven.apache.org/install.html) installation guides for alternatives. For WSL builds, use the separate [WSL build-tool steps](../wsl/SETUP_PLAYBOOK.md#6b-optional-gradle-or-maven).

### WSL tools and Windows equivalents

| WSL tool or feature | Windows equivalent |
|---|---|
| `zsh-autosuggestions`, `zsh-syntax-highlighting` | PSReadLine, included with PowerShell 7; configure history predictions and key bindings below |
| `zoxide` | Same tool on Windows; the profile initializes its `z` and `zi` commands |
| `eza`, `bat`, `rg`, `fd`, `fzf`, `glow` | Same CLI tools; install fzf through mise below. Eza icons need a Nerd Font |
| `neovim`, `httpie`, `bottom`, `du-dust` | Same tools; install the HTTPie CLI through pipx below |
| `gnupg`, `groovy` | Gpg4win and mise-managed Groovy |
| `tree` | Built into Windows (`tree /F`); eza also provides `eza --tree` |
| `curl` | Built into current Windows versions as `curl.exe`; use the `.exe` name to avoid the Windows PowerShell `curl` alias |
| `wget`, `unzip` | Use `wget.exe`, `Invoke-WebRequest` or `curl.exe`; use `Expand-Archive` or `tar.exe` for archives |
| `tmux` | Use Windows Terminal tabs and panes |
| `pipx`, `npm`, `cargo` | Install Python, nvm-windows, and Rustup above; use `py -m pip install --user pipx` if you need pipx |

Gradle, Maven, `lynx`, and Linux shell plugins are not required for this PowerShell setup. Use WSL tools for WSL builds and Windows tools for native builds. Windows includes `tree` and `curl.exe`; there is no need to install separate Winget packages for them.

### Additional optional CLI tools

Install only what you need. Check each command with `Get-Command <tool>` first (replace `<tool>` with its name). Windows `curl.exe`, the `wget` equivalent, and the alternative to `tmux` are already covered above; `snap` is Linux-only and can be set up in [WSL](../wsl/SETUP_PLAYBOOK.md#additional-optional-cli-tools).

For the following native Windows tools, first install [Scoop](https://scoop.sh/) if needed, then run only the desired command:

| Tool | Use | Optional installation |
|---|---|---|
| `k9s` | Browse Kubernetes clusters in a terminal | `scoop install main/k9s` |
| `kubectl` | Manage Kubernetes resources | `scoop install main/kubectl` |
| `jq` | Filter and transform JSON | `scoop install main/jq` |
| `gh` | Work with GitHub issues, pull requests, and repositories | `scoop install main/gh` |

Use a kubectl version compatible with the target cluster. For `lazygit`, a terminal UI for Git, run `winget install --id JesseDuffield.lazygit --exact`. For Azure CLI (`az`), which manages Azure resources, run `winget install --id Microsoft.AzureCLI --exact`. Reopen PowerShell if needed, then check each selected tool's version (for example, `az version` or `lazygit --version`).

**PostgreSQL client (`psql`):** Query PostgreSQL databases. Download an appropriate Windows binary ZIP from the [PostgreSQL Windows downloads page](https://www.postgresql.org/download/windows/), extract it, and add its `bin` directory to your Windows `PATH`. Open a new PowerShell session and run `psql --version`. The archive contains server binaries too; extracting it does not require setting up a server.

**SQL Server tools (`sqlcmd` and `bcp`):** Run SQL scripts or bulk import/export SQL Server data. Download and install the Microsoft Command Line Utilities and required ODBC driver from the [bcp installation guide](https://learn.microsoft.com/en-us/sql/tools/bcp/bcp-download-install?view=sql-server-ver17); the utilities include both `bcp` and ODBC `sqlcmd`. Reopen PowerShell and check `bcp -v` and `sqlcmd -?`. These tools are separate from PostgreSQL's `psql`.

**pnpm:** Manage Node.js packages and workspaces. With the desired nvm-windows Node.js version active, run `npm install -g pnpm@latest`, then `pnpm --version`. Use the version required by the project; global npm packages may need reinstalling when switching Node versions.

### Install HTTPie CLI with pipx

The `HTTPie.HTTPie` Winget package is the desktop application, not the CLI. After installing Python, install pipx and the CLI for the current user:

```powershell
py -3.12 -m pip install --user pipx
py -3.12 -m pipx ensurepath
py -3.12 -m pipx install httpie
```

Open a new terminal after `ensurepath`, then check `pipx --version` and `http --version`. Use pipx for other isolated Python CLI tools as needed.

## 2. Install a Meslo Nerd Font

The other machine uses the Meslo font installed by Oh My Posh:

```powershell
oh-my-posh font install meslo
```

In Windows Terminal, open **Settings → Profiles → PowerShell → Appearance**, and choose the installed `MesloLGM Nerd Font` face. The reference profile uses 90% opacity. If the font face is not listed, reopen Windows Terminal and select the Meslo Nerd Font name shown in its font list.

Alternatively, to keep the existing MesloLGS NF setup, run:

```powershell
$fontDir = Join-Path $env:USERPROFILE 'Downloads\MesloLGS'
New-Item -ItemType Directory -Path $fontDir -Force | Out-Null

Invoke-WebRequest 'https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Regular.ttf' `
    -OutFile (Join-Path $fontDir 'MesloLGS NF Regular.ttf')
Invoke-WebRequest 'https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold.ttf' `
    -OutFile (Join-Path $fontDir 'MesloLGS NF Bold.ttf')
Invoke-WebRequest 'https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Italic.ttf' `
    -OutFile (Join-Path $fontDir 'MesloLGS NF Italic.ttf')
Invoke-WebRequest 'https://github.com/romkatv/powerlevel10k-media/raw/master/MesloLGS%20NF%20Bold%20Italic.ttf' `
    -OutFile (Join-Path $fontDir 'MesloLGS NF Bold Italic.ttf')

explorer $fontDir
```

Open each font file and choose **Install**, then select `MesloLGS NF` as the PowerShell profile's font face.

## 3. Match the WSL Alacritty colors

In Windows Terminal, open **Settings → Open JSON file** and add this object to the top-level `schemes` array:

```json
{
    "name": "WSL Navy",
    "background": "#011423",
    "foreground": "#CBE0F0",
    "black": "#1b2a3b",
    "red": "#fc5d7c",
    "green": "#86e1fc",
    "yellow": "#e2b86b",
    "blue": "#7b97c2",
    "purple": "#ee64ac",
    "cyan": "#57d9c6",
    "white": "#cbebf8",
    "brightBlack": "#1b2a3b",
    "brightRed": "#fc5d7c",
    "brightGreen": "#86e1fc",
    "brightYellow": "#e2b86b",
    "brightBlue": "#7b97c2",
    "brightPurple": "#ee64ac",
    "brightCyan": "#57d9c6",
    "brightWhite": "#cbebf8"
}
```

Then return to **Profiles → PowerShell → Appearance**, select the `WSL Navy` color scheme, and set opacity to `90%` if you want to match Alacritty. Windows transparency effects must be enabled for opacity to be visible. These settings need not change other terminal profiles.

## 4. Configure the PowerShell profile

In PowerShell 7, create the profile if necessary and open it for editing:

```powershell
New-Item -ItemType Directory -Path (Split-Path -Parent $PROFILE) -Force | Out-Null
if (-not (Test-Path -LiteralPath $PROFILE)) {
    New-Item -ItemType File -Path $PROFILE | Out-Null
}
notepad $PROFILE
```

Merge the following reference into `$PROFILE`; back it up first and preserve existing customizations. Install PSFzf before enabling its import (`Install-Module PSFzf -Scope CurrentUser -Repository PSGallery -Force`). Do not copy another machine's absolute Git or theme paths.

```powershell
Import-Module PSReadLine

Set-PSReadLineOption -HistorySaveStyle SaveIncrementally
Set-PSReadLineOption -MaximumHistoryCount 10000
Set-PSReadLineOption -Colors @{ Parameter = '#FC5D7C' }
if ($Host.UI.SupportsVirtualTerminal -and -not [Console]::IsOutputRedirected) {
    Set-PSReadLineOption -PredictionSource History
    Set-PSReadLineOption -PredictionViewStyle InlineView
}
Set-PSReadLineKeyHandler -Key UpArrow -Function HistorySearchBackward
Set-PSReadLineKeyHandler -Key DownArrow -Function HistorySearchForward

oh-my-posh init pwsh --config (Join-Path (Split-Path -Parent $PROFILE) 'minimal-blue.omp.json') | Invoke-Expression
(& mise activate pwsh) | Out-String | Invoke-Expression
(& zoxide init powershell) | Out-String | Invoke-Expression
$env:BAT_PAGER = 'builtin'

function ll {
    eza --long --all --header --icons=always --group-directories-first @args
}

function la {
    eza --all --icons=always --group-directories-first @args
}

function lt2 {
    eza --tree --level=2 --icons=always @args
}

Set-Alias -Name grep -Value rg.exe
Set-Alias -Name vi -Value nvim.exe

# Git for Windows aliases are machine-specific; see the path note below.
$gitExe = (Get-Command git.exe -ErrorAction Stop).Source
$gitRoot = Split-Path (Split-Path $gitExe -Parent) -Parent
$gitUsrBin = Join-Path $gitRoot 'usr\bin'
Set-Alias -Name tac -Value (Join-Path $gitUsrBin 'tac.exe')
Set-Alias -Name ssh -Value (Join-Path $gitUsrBin 'ssh.exe')
Set-Alias -Name ssh-keygen -Value (Join-Path $gitUsrBin 'ssh-keygen.exe')
Set-Alias -Name ssh-add -Value (Join-Path $gitUsrBin 'ssh-add.exe')
Set-Alias -Name scp -Value (Join-Path $gitUsrBin 'scp.exe')
Set-Alias -Name sftp -Value (Join-Path $gitUsrBin 'sftp.exe')

Import-Module PSFzf
Set-PsFzfOption -PSReadlineChordProvider 'Ctrl+t' -PSReadlineChordReverseHistory 'Ctrl+r'
```

The Git aliases above assume the standard `...\Git\cmd\git.exe` layout and intentionally select Git for Windows' OpenSSH client. Check `Get-Command git.exe` and the files in Git's `usr\bin` first. Keep your existing SSH configuration and private keys out of this repository. If you prefer Windows' OpenSSH client, omit the SSH aliases. The reference profile keeps PowerShell's normal `cd` and `ls` behavior.

Create `minimal-blue.omp.json` beside the profile from the [prompt theme reference](minimal-blue-prompt.md). Then save the profile and reload it:

```powershell
. $PROFILE
```

PSReadLine provides syntax highlighting, and PowerShell provides Tab completion by default. Suggestions come from saved history; press **Right Arrow** to accept one, **Up/Down** to search matching history, or **Ctrl+R** to search history (PSFzf rebinds Ctrl+R to fuzzy history). The `zoxide` initialization adds `z` and `zi` without replacing `cd` or `ls`. `grep` is an alias for ripgrep, so its arguments and defaults are ripgrep's, not necessarily GNU grep's. Use `bat` explicitly; PowerShell's `cat` remains unchanged. `BAT_PAGER=builtin` selects bat's built-in pager.

The Oh My Posh theme shows a folder icon and up to two directory names, the Git branch, a failure exit code, and right-aligned 24-hour time when it fits. Initialize Oh My Posh before mise activation so mise can wrap the prompt, and replace any old prompt initialization rather than defining two prompts.

Git for Windows also provides `tac.exe` and OpenSSH, commonly under `C:\Program Files\Git\usr\bin`. If you want to use those versions, locate and configure them explicitly for your installation rather than copying the other machine's absolute paths or replacing your existing SSH configuration. Do not copy private keys or credentials into the repository.

### Fuzzy history and file selection

Install `fzf` through mise and PSFzf for the current user:

```powershell
mise use --global fzf@latest
Install-Module PSFzf -Scope CurrentUser -Force
```

The profile snippet above imports PSFzf after mise activation. `Ctrl+T` opens an interactive provider selector; `Ctrl+R` opens fuzzy history search instead of PSReadLine's standard search. `fzf` can also be used directly, for example `rg --files | fzf` or `fd --type f | fzf`. For navigation and search examples, see the [tools manual](tools-manual.md).

## 5. Windows Terminal settings

In **Settings → Open JSON file**, merge the `WSL Navy` scheme into `schemes` (see section 3 above). In the PowerShell profile entry, set `colorScheme` to `WSL Navy`, `opacity` to `90`, and `font.face` to `MesloLGM Nerd Font`. For example, merge these fields into the existing PowerShell profile object:

```json
{
    "colorScheme": "WSL Navy",
    "font": {
        "face": "MesloLGM Nerd Font"
    },
    "opacity": 90
}
```

Keep the existing profile GUID and command line; do not replace the whole Windows Terminal settings file with another machine's snapshot. Windows transparency effects must be enabled for opacity to be visible. Restart Terminal after font installation if the face is not listed.

## 6. Configuration snapshots and migration

Keep documented snapshots under a local `configs` directory when you are ready to capture your own working configuration:

- `Microsoft.PowerShell_profile.ps1`: current PowerShell 7 profile.
- `windows-terminal.settings.json`: Windows Terminal settings, with your profile GUID.
- `mise.config.toml`: global mise tool selections.
- `minimal-blue.omp.json`: Oh My Posh theme.
- `ssh.config`: SSH client configuration, only after reviewing it for private or sensitive values.

Snapshots are references, not automatically synchronized with live configuration. Refresh them after intentional changes. Never put private SSH keys, passphrases, or credentials in the repository. For migration, install tools first; merge profile and terminal settings rather than replacing machine-specific defaults; review mise versions and SSH configuration; then verify the prompt, history, and tools in a new terminal. See the [setup checklist](setup-checklist.md).

## 7. Verify the setup

Open a new PowerShell tab and check:

```powershell
eza --version
rg --version
fd --version
zoxide --version
oh-my-posh version
mise --version
fzf --version
nvim --version
http --version
gpg --version
ssh -V
wget.exe --version
tree /F
curl.exe --version
```

Confirm that the prompt shows up to two directories, displays a Git branch inside a repository, and shows a failed command's exit code; check that `ll` shows icons and PSReadLine suggestions appear after matching commands have been saved to history. Test the prompt in a narrow terminal as well. If a freshly installed command is missing, restart Windows Terminal or VS Code to refresh the inherited environment. Check the [Neovim setup guide](neovim-setup.md) if you want to install the reference editor configuration.