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
