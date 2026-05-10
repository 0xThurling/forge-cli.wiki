# LSP Setup for `forge.lua`

To get the best development experience when editing your `forge.lua` file, you should configure your Lua Language Server (LSP) to recognize the Forge API definitions.

Forge automatically generates a `definitions.lua` file inside your project's `.config/forge/definitions/` directory. This file contains the type definitions and function signatures for the `forge.*` API.

## Neovim (using `lua-language-server`)

If you are using Neovim with `nvim-lspconfig` and `lua-language-server`, you can add the generated definitions to your workspace library.

Add the following to your LSP configuration (typically in `init.lua` or a dedicated LSP config file):

```lua
require'lspconfig'.lua_ls.setup {
  settings = {
    Lua = {
      workspace = {
        -- Make the server aware of Forge's generated definitions
        library = {
          "./.config/forge/definitions"
        },
      },
    },
  },
}
```

## Visual Studio Code

For VS Code, if you are using the **Lua by sumneko** extension:

1. Create or open the `.vscode/settings.json` file in your project root.
2. Add the path to the Forge definitions to the `Lua.workspace.library` setting:

```json
{
  "Lua.workspace.library": [
    "./.config/forge/definitions"
  ]
}
```

## Why do this?

By pointing your LSP to the `definitions.lua` file, you will gain:
- **Autocompletion**: Suggestions for `forge.log`, `forge.config`, etc.
- **Type Checking**: Hovering over functions will show their parameters and return types.
- **Error Detection**: The LSP will warn you if you call a Forge function with the wrong arguments.

---

*Note: Ensure you have run `forge create` or `forge build` at least once to generate the `.config` directory and its contents.*
