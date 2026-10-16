# RyvoAdmin Wiki

Welcome to the official documentation for **RyvoAdmin**, a Roblox game administration and pentesting kit.

> Looking for the source code? Head to the [GitHub repository](https://github.com/Ryvora/RyvoAdmin).

## Getting Started

1. Copy the loader below into your executor.
2. Click **Execute**.
3. Click the floating button in the top-left to open the console.
4. Type `help` to list every command.

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/Ryvora/RyvoAdmin/refs/heads/main/loadstring.luau"))()
```

### Requirements

RyvoAdmin expects a modern executor that provides:

| Function | Purpose |
| --- | --- |
| `loadstring` | Loads the script and its modules |
| `game:HttpGet` | Downloads the modules |
| `getgenv()` / `_G` | Shares state between modules |
| `identifyexecutor()` | Reported in notifications |
| `gethui()` | Parents the GUI under a protected container |
| `setclipboard` | Used by `copypos` / `copycframe` |

### Custom source

Every module is fetched from a single base URL, stored as `source` in the default config. The default is:

```
https://raw.githubusercontent.com/Ryvora/RyvoAdmin/refs/heads/main/src/
```

To load the whole kit from somewhere else (for example your own fork or a mirror), change that value inside `loadstring.luau`:

```lua
config.source = config.source or "https://raw.githubusercontent.com/YourName/RyvoAdmin/refs/heads/main/src/"
```

Or set it before the loader runs - any value already present in `genv.Ryvora__RyvoAdminConfig` is preserved:

```lua
local genv = (type(getgenv) == "function") and getgenv() or _G
genv.Ryvora__RyvoAdminConfig = { source = "https://raw.githubusercontent.com/YourName/RyvoAdmin/refs/heads/main/src/" }
loadstring(game:HttpGet("https://raw.githubusercontent.com/Ryvora/RyvoAdmin/refs/heads/main/loadstring.luau"))()
```

## Using the Console

- Click the round button (top-left by default) to open the command box.
- Start typing for live autocomplete, then press **Enter** to run a command.
- Press **Escape** or click away to close it.
- Commands such as `fly` and `noclip` add their own draggable floating button.

## Commands

| Page | Commands | Description |
| --- | --- | --- |
| [[fly]] | `fly` (`fl`), `unfly` (`stopfly`) | Fly around the map |
| [[noclip]] | `noclip` (`nc`, `phase`), `clip` (`unnc`, `unnoclip`, `unphase`) | Walk through walls |
| [[walkspeed]] | `walkspeed` (`ws`, `speed`) `<speed>`, `unwalkspeed` (`unws`, `unspeed`) | Change your walk speed |
| [[copypos]] | `copypos` (`cpos`), `copycframe` (`ccf`) | Copy your position / CFrame |
| [[desync]] | `desync`, `undesync` (`nodesync`), `bringdesync`, `todesync` | Desync your character |
| [[help]] | `help` (`commands`, `cmds`) `[query]` | Open the in-game help window |

## Links

- [GitHub Repository](https://github.com/Ryvora/RyvoAdmin)
- [Report an Issue](https://github.com/Ryvora/RyvoAdmin/issues)
