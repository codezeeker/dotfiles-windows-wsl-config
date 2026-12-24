# Terminal Productivity Tools — npm, pip, cargo

A reference guide for modern CLI productivity tools installable via npm, pipx, and cargo. Suited for a DevOps, Kubernetes, and research-heavy workflow on Ubuntu/WSL.

---

## Modern Linux Tooling

These tools are most useful in combination. The WSL setup installs `bat`, `eza`, and `zoxide`; `ripgrep` and `fd` are included in the cargo suggestions below. Install `fzf` and `glow` separately if you want to use the interactive and Markdown-preview examples.

| Tool | Replaces or improves | Useful for |
|------|----------------------|------------|
| `rg` (ripgrep) | `grep` | Fast project-wide text search |
| `fd` | `find` | Simple file discovery |
| `fzf` | Manual filtering | Interactive fuzzy selection |
| `bat` | `cat` | Syntax-highlighted file previews |
| `glow` | Plain Markdown output | Reading Markdown in the terminal |
| `eza` | `ls` | Detailed and tree-style directory listings |
| `zoxide` | Repeated `cd` paths | Jumping to frequently visited directories |

### Practical examples

```bash
# Search text or filenames across a project
rg "login|auth|token" .
rg --files | fzf

# Search only the current directory's top level
rg --files --max-depth 1 -g '*detail*'

# Browse files with a live preview
fd --type f | fzf --preview 'bat --color=always --style=numbers {}'

# Browse Markdown and render a selected file
file=$(fd --type f -e md | fzf)
[ -n "$file" ] && glow "$file"

# Inspect a directory and jump to a known path
eza -la
eza --tree --level=2
z work
```

In `fzf`, type a few characters to narrow the list, use the arrow keys to select a result, and press Enter. For a terminal Markdown browser, use `glow README.md`; for syntax highlighting and line numbers, use `bat path/to/file`.

### Useful combinations

- `fd --type f | fzf --preview 'bat --color=always {}'` browses files with previews.
- `fd --type f -e md | fzf` interactively selects a Markdown file to render with `glow`.
- `rg -n "useQuery" src | fzf` searches code, then narrows matching lines interactively.
- `zoxide query -l | fzf` browses directories known to zoxide.

For repeated workflows, define short shell functions in `~/.zshrc` that combine `fd`, `fzf`, and a preview tool. Add them only after installing the commands they call; this repository currently does not include a `.zshrc`.

---

## npm Globals (with nvm-managed Node.js)

Use nvm to install and switch Node.js versions; npm is bundled with each selected Node.js version. Do not install Node.js or npm separately with `apt`. Before installing these npm packages, activate the LTS version managed by nvm:

```bash
nvm install --lts
nvm use --lts
node --version
npm --version
```

For native Windows PowerShell, use nvm-windows as described in [`windows-pshell.md`](../powershell-powerup/windows-pshell.md). Global npm packages are associated with the active Node.js version.

**Install all:**
```bash
npm install -g \
  tldr \
  prettier \
  http-server \
  npm-check-updates \
  fkill-cli
```

| Tool | Command | What it does |
|------|---------|--------------|
| tldr | `tldr <command>` | Simplified, example-driven man pages |
| prettier | `prettier --write .` | Opinionated code formatter for JS/TS/JSON/YAML |
| http-server | `http-server` | Instant local HTTP server in any directory |
| npm-check-updates | `ncu` | Shows and updates outdated npm package versions |
| fkill-cli | `fkill` | Interactive fuzzy process killer |

---

## pip / pipx

**Install all:**
```bash
pipx install httpie
pipx install rich-cli
pipx install posting
pipx install yt-dlp
pipx install thefuck
```

| Tool | Command | What it does |
|------|---------|--------------|
| httpie | `http GET api.example.com` | Beautiful, human-friendly HTTP client |
| rich-cli | `rich file.py` | Syntax-highlighted file viewer in terminal |
| posting | `posting` | TUI API client — Postman inside your terminal |
| yt-dlp | `yt-dlp <url>` | Download video/audio from YouTube and 1000+ sites |
| thefuck | `fuck` | Auto-corrects your last mistyped command |

---

## cargo (Rust — fastest binaries)

**Install all:**
```bash
cargo install \
  ripgrep \
  fd-find \
  bottom \
  du-dust \
  tokei \
  procs
```

| Tool | Command | What it does |
|------|---------|--------------|
| ripgrep | `rg <pattern>` | Blazing fast `grep` replacement, respects `.gitignore` |
| fd-find | `fd <name>` | Faster, friendlier `find` replacement |
| bottom | `btm` | Beautiful `htop` replacement with graphs and charts |
| du-dust | `dust` | Visual disk usage — intuitive `du` replacement |
| tokei | `tokei` | Counts lines of code by language in a project |
| procs | `procs` | Modern coloured `ps` replacement |

---

## Top 3 to Install First

Given a DevOps + research workflow, these three deliver immediate daily value:

```bash
cargo install ripgrep bottom du-dust
pipx install httpie
```

| Tool | Why first |
|------|-----------|
| `rg` (ripgrep) | Replaces `grep` everywhere — faster and smarter |
| `btm` (bottom) | Replaces `htop` — better system visibility |
| `http` (httpie) | Replaces `curl` for all API testing and debugging |

---

## Add to `updateall` alias

Keep all tools updated by appending to your existing `updateall` alias in `~/.zshrc`:

```bash
alias updateall="sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y && \
  nvm install --lts --reinstall-packages-from=current 2>/dev/null && \
  npm update -g 2>/dev/null && \
  pip3 install --upgrade pip 2>/dev/null && \
  pipx upgrade-all 2>/dev/null && \
  rustup update 2>/dev/null && \
  cargo install-update -a 2>/dev/null && \
  echo '✅ All updated'"
```

> Note: `cargo install-update` requires `cargo install cargo-update` first.

```bash
cargo install cargo-update
```

