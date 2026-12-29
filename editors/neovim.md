# Neovim configuration

The following changes should be made to your `init.lua`:

## Filetype

```lua
vim.filetype.add({ extension = { jai = "jai" } })
```

## Treesitter

Install [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) and its requirements. For example, with Neovim's built-in plugin manager (requires Neovim 0.12 or newer):

```lua
-- Optional: update the parsers when nvim-treesitter is updated.
vim.api.nvim_create_autocmd("PackChanged", {
  callback = function(args)
    if args.data.spec.name == "nvim-treesitter" and args.data.kind == "update" then
      if not args.data.active then
        vim.cmd.packadd("nvim-treesitter")
      end
      vim.cmd("TSUpdate")
    end
  end,
  group = vim.api.nvim_create_augroup("treesitter-update", { clear = true }),
})

vim.pack.add({ "https://github.com/nvim-treesitter/nvim-treesitter" })
```

Then add the Jai parser:

```lua
-- Register the Jai parser, which is not included in nvim-treesitter.
vim.api.nvim_create_autocmd("User", {
  pattern = "TSUpdate",
  callback = function()
    require("nvim-treesitter.parsers").jai = {
      install_info = {
        url = "https://github.com/SogoCZE/tree-sitter-jai",
        queries = "queries",
      },
    }
  end,
  group = vim.api.nvim_create_augroup("jai-treesitter-parser", { clear = true }),
})

-- Install the parser if it is not installed yet. This should also include any other languages you use.
require("nvim-treesitter").install({ "jai" })

-- Enable highlighting.
vim.api.nvim_create_autocmd("FileType", {
  pattern = "jai",
  callback = function(args)
    pcall(vim.treesitter.start, args.buf)
  end,
  group = vim.api.nvim_create_augroup("jai-treesitter-start", { clear = true }),
})
```

Restart Neovim. The parser is installed automatically; once that is done, reopen your Jai files to see the highlighting.

## Sticky context (optional)

To keep the headers of the surrounding blocks visible while scrolling, install [nvim-treesitter-context](https://github.com/nvim-treesitter/nvim-treesitter-context). Its Jai query is installed together with the parser:

```lua
vim.pack.add({ "https://github.com/nvim-treesitter/nvim-treesitter-context" })
```
