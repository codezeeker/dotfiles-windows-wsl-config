# Neovim Setup

The reference configuration uses `init.lua` with line numbers, mouse support, four-space indentation (two spaces for Markdown, JSON, JSONC, and XML), lazy.nvim, file browsing and fuzzy search, Git signs, completion, and language servers.

## Install on another Windows machine

1. Install Neovim and Git as described in [windows-pshell.md](windows-pshell.md). Install Python and a JDK if your language servers or plugins require them.
2. Run `nvim --headless "+echo stdpath('config')" +qa` to find the Neovim configuration directory. If it already contains configuration, review and merge it instead of overwriting.
3. Create `init.lua` in that directory and use the reference configuration below.
4. Open Neovim. The first launch installs plugins using Git. Install the language servers you need:

   ```vim
   :MasonInstall json-lsp lemminx marksman typescript-language-server
   :MasonInstall jdtls
   ```

   Wait for installation to finish, then restart Neovim. This downloads language servers and their dependencies.

The Java language-server project may run build tooling; open only projects you trust. Java support needs a JDK available in the environment. The active mise configuration controls the Java version when mise is activated in PowerShell.

## `init.lua`

```lua
vim.g.mapleader = " "

vim.opt.number = true
vim.opt.mouse = "a"
vim.opt.termguicolors = true
vim.opt.expandtab = true
vim.opt.shiftwidth = 4
vim.opt.tabstop = 4
vim.opt.signcolumn = "yes"

vim.cmd.colorscheme("habamax")
vim.cmd("syntax enable")

vim.api.nvim_create_autocmd("FileType", {
    pattern = { "markdown", "json", "jsonc", "xml" },
    callback = function()
        vim.opt_local.shiftwidth = 2
        vim.opt_local.tabstop = 2
    end,
})

local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not vim.uv.fs_stat(lazypath) then
    local output = vim.fn.system({
        "git",
        "clone",
        "--filter=blob:none",
        "--branch=stable",
        "https://github.com/folke/lazy.nvim.git",
        lazypath,
    })
    if vim.v.shell_error ~= 0 then
        error("Failed to install lazy.nvim: " .. output)
    end
end
vim.opt.rtp:prepend(lazypath)

require("lazy").setup({
    {
        "nvim-tree/nvim-tree.lua",
        dependencies = { "nvim-tree/nvim-web-devicons" },
        opts = {},
        keys = {
            { "<leader>e", "<cmd>NvimTreeToggle<cr>", desc = "Toggle file tree" },
        },
    },
    {
        "ibhagwan/fzf-lua",
        dependencies = { "nvim-tree/nvim-web-devicons" },
        opts = {},
        keys = {
            { "<leader>ff", "<cmd>FzfLua files<cr>", desc = "Find files" },
            { "<leader>fg", "<cmd>FzfLua live_grep<cr>", desc = "Search contents" },
            { "<leader>gs", "<cmd>FzfLua git_status<cr>", desc = "Git status" },
        },
    },
    {
        "lewis6991/gitsigns.nvim",
        opts = {},
    },
    {
        "hrsh7th/nvim-cmp",
        dependencies = {
            "hrsh7th/cmp-nvim-lsp",
            "hrsh7th/cmp-buffer",
            "hrsh7th/cmp-path",
        },
        config = function()
            local cmp = require("cmp")
            cmp.setup({
                snippet = {
                    expand = function(args)
                        vim.snippet.expand(args.body)
                    end,
                },
                mapping = cmp.mapping.preset.insert({
                    ["<C-Space>"] = cmp.mapping.complete(),
                    ["<C-e>"] = cmp.mapping.abort(),
                    ["<CR>"] = cmp.mapping.confirm({ select = false }),
                }),
                sources = cmp.config.sources({
                    { name = "nvim_lsp" },
                    { name = "path" },
                }, {
                    { name = "buffer" },
                }),
            })
        end,
    },
    {
        "neovim/nvim-lspconfig",
        dependencies = {
            "mason-org/mason.nvim",
            "hrsh7th/cmp-nvim-lsp",
        },
        config = function()
            local capabilities = require("cmp_nvim_lsp").default_capabilities()

            for _, server in ipairs({
                "jdtls",
                "jsonls",
                "lemminx",
                "marksman",
                "ts_ls",
            }) do
                vim.lsp.config(server, { capabilities = capabilities })
                vim.lsp.enable(server)
            end
        end,
    },
}, {
    lockfile = vim.fn.stdpath("data") .. "/lazy-lock.json",
    checker = { enabled = false },
})

vim.api.nvim_create_autocmd("LspAttach", {
    callback = function(event)
        local opts = { buffer = event.buf }
        vim.keymap.set("n", "gd", vim.lsp.buf.definition, opts)
        vim.keymap.set("n", "K", vim.lsp.buf.hover, opts)
        vim.keymap.set("n", "<leader>rn", vim.lsp.buf.rename, opts)
        vim.keymap.set("n", "<leader>ca", vim.lsp.buf.code_action, opts)
        vim.keymap.set("n", "<leader>d", vim.diagnostic.open_float, opts)
    end,
})
```

The reference machine's Mason download for JDTLS returned 404; it used an Eclipse JDT Language Server release downloaded from the official source and verified against its published checksum. If Mason cannot install JDTLS on your machine, use that verified-release approach and ensure `jdtls` is on `PATH`. Do not trust an unverified executable download.

## Everyday keys

Press **Esc** first to enter Normal mode. The leader key is **Space**.

| Keys | Action |
|---|---|
| `Space`, `e` | Toggle the file tree; Enter opens a file |
| `Space`, `f`, `f` | Find files |
| `Space`, `f`, `g` | Search file contents |
| `Space`, `g`, `s` | Show Git status |
| `gd` | Go to definition |
| `K` | Show symbol information |
| `Space`, `r`, `n` | Rename a symbol |
| `Space`, `c`, `a` | Show code actions |
| `Space`, `d` | Show diagnostics at the cursor |

The last four LSP actions require an active language server. In Insert mode, **Ctrl+Space** opens completion; select an item and press Enter to accept it. Use `:Lazy` to review and update plugins. Use `:Mason` to inspect and update language servers. Keep the dotfiles configuration when migrating; installed plugins, LSP servers, and project build state are not stored here.
