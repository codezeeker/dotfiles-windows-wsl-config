# PowerShell Setup Checklist

Use this as a migration checklist. The boxes are intentionally unchecked; verify each item on the destination machine before marking it complete. Rust was skipped in the reference setup because it was not needed.

## Terminal and shell

- [ ] Install PowerShell 7 and make it the Windows Terminal default.
- [ ] Install Oh My Posh and a Meslo Nerd Font; set the PowerShell profile font.
- [ ] Configure the [minimal blue prompt](minimal-blue-prompt.md).
- [ ] Configure PSReadLine history and inline suggestions.
- [ ] Apply the `WSL Navy` scheme and 90% opacity to the PowerShell profile only.
- [ ] Install Git and verify the prompt's branch display.
- [ ] Install ripgrep, fd, eza, and zoxide; configure and test profile helpers.
- [ ] Install glow, bottom, dust, Neovim, bat, and wget; verify curl is available.
- [ ] Configure `tac` and, if desired, Git for Windows OpenSSH aliases.
- [ ] Configure bat's built-in pager.

## Language runtimes and tools

- [ ] Install Python 3.12 and pipx; install the HTTPie CLI with pipx.
- [ ] Install nvm-windows without installing Node.js separately.
- [ ] Install and verify Node.js 21 and npm using nvm-windows, if needed for compatibility.
- [ ] Install and select Node.js 24 LTS using nvm-windows.
- [ ] Install mise for Windows and verify it in a new PowerShell session.
- [ ] Install and verify Temurin 25 through mise.
- [ ] Activate mise in the PowerShell profile and verify `java`, `javac`, and `JAVA_HOME`.
- [ ] Install and verify Groovy through mise.
- [ ] Install Gpg4win and verify GPG.
- [ ] Install fzf through mise and PSFzf; configure Ctrl+T and Ctrl+R.
- [ ] Verify Node.js, npm, and all selected command-line tools in a new terminal.
- [ ] Save reviewed configuration snapshots and the [tools manual](tools-manual.md).

## Git and SSH

- [ ] Check company requirements and existing Git identity and SSH keys.
- [ ] Configure the appropriate global Git identity.
- [ ] Create an RSA SSH key only if required, and register its public key with Azure DevOps.
- [ ] Verify SSH authentication to Azure DevOps.
- [ ] Clone and verify an Azure repository using its SSH remote.
- [ ] Document the approved setup in your local notes without recording secrets.

## Fuzzy search and Neovim

- [ ] Try Ctrl+T, Ctrl+R, and zoxide's `zi` interactively in Windows Terminal.
- [ ] Configure Neovim settings, plugins, and key bindings from the [Neovim setup guide](neovim-setup.md).
- [ ] Save and document the Neovim configuration in the dotfiles repository.
- [ ] Try Neovim's file tree, file search, completion, and Git signs.
- [ ] Review the prompt, terminal color, opacity, and utility aliases after use.

## Skipped for now

- Rust: not needed in the reference setup.
