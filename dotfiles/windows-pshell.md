# Windows PowerShell Developer Terminal Setup

This guide sets up a native Windows PowerShell environment with a similar look and feel to the WSL Alacritty setup: MesloLGS NF, a dark navy palette, a two-directory prompt with Git branch, history suggestions, and modern CLI tools.

Use **PowerShell 7** in **Windows Terminal** for the commands and profile below. This is separate from the existing Alacritty config, which launches WSL Ubuntu.

## 1. Install PowerShell, Windows Terminal, and CLI tools

Open PowerShell or Windows Terminal and run:

```powershell
$packages = @(
    'Microsoft.PowerShell',
    'Microsoft.WindowsTerminal',
    'Git.Git',
    'GnuPG.Gpg4win',
    'BurntSushi.ripgrep.MSVC',
    'sharkdp.fd',
    'sharkdp.bat',
    'eza-community.eza',
    'ajeetdsouza.zoxide',
    'junegunn.fzf',
    'Neovim.Neovim',
    'HTTPie.HTTPie',
    'charmbracelet.glow',
    'Clement.bottom',
    'bootandy.dust',
    'Apache.Groovy.5',
    'Python.Python.3.12',
    'CoreyButler.NVMforWindows',
    'Rustlang.Rustup'
)

foreach ($id in $packages) {
    winget install --id $id --exact --source winget `
        --accept-source-agreements --accept-package-agreements
}
```

Close and reopen the terminal after installation so its `PATH` picks up the new commands. Check that PowerShell 7 is running with:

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

### WSL tools and Windows equivalents

| WSL tool or feature | Windows equivalent |
|---|---|
| `zsh-autosuggestions`, `zsh-syntax-highlighting` | PSReadLine, included with PowerShell 7; configure history predictions and key bindings below |
| `zoxide` | Same tool on Windows; the profile initializes its `z` and `zi` commands |
| `eza`, `bat`, `rg`, `fd`, `fzf`, `glow` | Same CLI tools, installed above; eza icons need a Nerd Font |
| `neovim`, `httpie`, `bottom`, `du-dust` | Same tools, installed above |
| `gnupg`, `groovy` | Gpg4win and Groovy 5, installed above |
| `tree` | Built into Windows (`tree /F`); eza also provides `eza --tree` |
| `curl` | Built into current Windows versions as `curl.exe`; use the `.exe` name to avoid the Windows PowerShell `curl` alias |
| `wget`, `unzip` | Use `Invoke-WebRequest`/`curl.exe` and `Expand-Archive` or `tar.exe` |
| `tmux` | Use Windows Terminal tabs and panes |
| `pipx`, `npm`, `cargo` | Install Python, nvm-windows, and Rustup above; use `py -m pip install --user pipx` if you need pipx |

`maven`, `lynx`, and Linux shell plugins are not required for this PowerShell setup. Keep using their WSL versions if a Windows build is not needed. Windows includes `tree` and `curl.exe`; there is no need to install separate Winget packages for them.

If you also want pipx-managed Python tools such as the ones in the WSL productivity guide:

```powershell
py -m pip install --user pipx
py -m pipx ensurepath
```

Open a new terminal after `ensurepath`.

## 2. Install MesloLGS Nerd Font

Run in PowerShell:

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

Open each font file and choose **Install**. In Windows Terminal, open **Settings → Profiles → PowerShell → Appearance**, set the font face to `MesloLGS NF`, and set the font size to `16`.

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

Then return to **Profiles → PowerShell → Appearance**, select the `WSL Navy` color scheme, and set opacity to `90%` if you want to match Alacritty.

## 4. Configure the PowerShell profile

In PowerShell 7, create the profile if necessary and open it for editing:

```powershell
New-Item -ItemType Directory -Path (Split-Path -Parent $PROFILE) -Force | Out-Null
if (-not (Test-Path -LiteralPath $PROFILE)) {
    New-Item -ItemType File -Path $PROFILE | Out-Null
}
notepad $PROFILE
```

Append the following to the profile. It enables persistent history, inline history predictions, arrow-key history search, zoxide, useful eza helpers, a two-directory prompt with the current Git branch, and an update function.

```powershell
Import-Module PSReadLine

Set-PSReadLineOption -HistorySaveStyle SaveIncrementally
Set-PSReadLineOption -MaximumHistoryCount 10000
Set-PSReadLineOption -PredictionSource History
Set-PSReadLineOption -PredictionViewStyle ListView
Set-PSReadLineKeyHandler -Key UpArrow -Function HistorySearchBackward
Set-PSReadLineKeyHandler -Key DownArrow -Function HistorySearchForward

Invoke-Expression (& { (zoxide init powershell | Out-String) })

function ll {
    eza --long --all --header --icons --group-directories-first @args
}

function la {
    eza --all --icons --group-directories-first @args
}

function lt2 {
    eza --tree --level=2 --icons @args
}

Set-Alias -Name grep -Value rg.exe
Set-Alias -Name vi -Value nvim.exe

function updateall {
    winget upgrade --all
}

function prompt {
    $parts = @($PWD.Path -split '[\\/]' | Where-Object { $_ })
    $shortPath = ($parts | Select-Object -Last 2) -join '\'
    $branch = $null

    if (Get-Command git -ErrorAction SilentlyContinue) {
        $previousExitCode = $global:LASTEXITCODE
        $branch = git branch --show-current 2>$null
        $global:LASTEXITCODE = $previousExitCode
    }

    $yellow = "$([char]27)[38;2;226;184;107m"
    $cyan = "$([char]27)[38;2;87;217;198m"
    $green = "$([char]27)[38;2;134;225;252m"
    $reset = "$([char]27)[0m"
    $firstLine = "${yellow}⚡ ${cyan}${shortPath}"

    if ($branch) {
        $firstLine += " ${green}${branch}"
    }

    return "$firstLine${reset}`n${cyan}❯${reset} "
}
```

Save the profile and reload it:

```powershell
. $PROFILE
```

PSReadLine provides syntax highlighting, and PowerShell provides Tab completion by default. The profile enables history-based suggestions; press **Up/Down** to search commands matching the text already typed, or **Ctrl+R** to search history. The `zoxide` initialization adds `z` and `zi`. The prompt shows the last two path components and, inside a Git repository, its current branch.

### Optional: fuzzy history and file selection

For `fzf` integration with PowerShell's history and file search, install the PSFzf module:

```powershell
Install-Module PSFzf -Scope CurrentUser -Force
```

Then add these lines to `$PROFILE` and reload it:

```powershell
Import-Module PSFzf
Set-PsFzfOption -PSReadlineChordProvider 'Ctrl+t' -PSReadlineChordReverseHistory 'Ctrl+r'
```

`Ctrl+T` opens an interactive provider selector; `Ctrl+R` opens fuzzy history search. `fzf` can also be used directly, for example `rg --files | fzf` or `fd --type f | fzf`.

## 5. Verify the setup

Open a new PowerShell tab and check:

```powershell
eza --version
rg --version
fd --version
zoxide --version
nvim --version
http --version
tree /F
curl.exe --version
```

Confirm that the prompt shows the last two directories, displays a Git branch inside a repository, that `ll` shows icons, and that PSReadLine suggestions appear as you type.