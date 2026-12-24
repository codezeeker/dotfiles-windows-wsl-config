# PowerShell Tools: Quick Manual

Open a new PowerShell 7 tab in Windows Terminal after installing tools. The helpers below are defined by the profile described in [windows-pshell.md](windows-pshell.md).

## Move between folders

```powershell
pwd                              # Show the current folder
cd C:\WORKSPACE\repo\dotfiles-windows-wsl-config # Go to a folder
cd ..                            # Go up one folder
cd ~                             # Go to your home folder
```

Zoxide remembers visited folders and provides `z` as a shortcut:

```powershell
z dotfiles                       # Jump to a known folder matching "dotfiles"
z repo dotfiles                  # Match more than one part of a path
z -                              # Return to the previous folder
zoxide query -l                  # List known folders
zi                               # Interactively select a known folder
```

Visit a folder with `cd` first if `z` does not know it yet.

## List files with eza

```powershell
ll                               # Detailed listing, including hidden files
la                               # Compact listing, including hidden files
lt2                              # Tree view, up to two levels
ll C:\WORKSPACE\repo             # List a specific folder
```

The helpers request icons and pass extra arguments to eza. The normal PowerShell `ls` command is unchanged. You can also use eza directly:

```powershell
eza                              # List the current folder
ll --sort=modified               # Detailed listing sorted by modification time
```

## Find files with fd

```powershell
fd config                       # Find names containing "config" below this folder
fd --type f --extension md      # Find Markdown files
fd --type d repo                # Find folders with "repo" in their names
fd --hidden config              # Include hidden entries
```

By default, fd respects ignore files such as `.gitignore`. Run `fd --help` for more options.

## Fuzzy search with fzf

```powershell
fd --type f | fzf               # Select a file from the current folder
zi                              # Select a previously visited folder and jump to it
```

Type to filter, use the arrow keys to select, and press Enter to confirm or Esc to cancel. In the command line, Ctrl+T inserts a selected path and Ctrl+R searches command history. PSFzf changes Ctrl+R from PSReadLine's normal history-search behavior.

## Search file contents with ripgrep

```powershell
rg 'PowerShell' .               # Search below the current folder
rg -n 'TODO'                    # Include line numbers
rg -ni 'powershell'             # Case-insensitive search with line numbers
rg -g '*.md' 'Git'              # Search only Markdown files
grep -n 'TODO'                  # grep is an alias for rg
```

The alias uses ripgrep's arguments and defaults, which are not identical to GNU grep. Run `rg --help` for options.

## Read files and update tools

Use `bat <file>` to view a file with syntax highlighting. In this profile, `$env:BAT_PAGER = 'builtin'` selects bat's built-in pager; `cat` remains PowerShell's normal alias. Run `winget upgrade --all` to review available Winget upgrades before accepting them.
