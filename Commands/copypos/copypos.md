# copypos

Copies your character's world position to the clipboard. `copycframe` copies the full orientation as well.

## Usage

```text
copypos
copycframe
```

| Command | Aliases | Copies |
| --- | --- | --- |
| `copypos` | `cpos` | A `Vector3` position |
| `copycframe` | `ccf` | A full `CFrame` |

## Output

`copypos`:

```lua
Vector3.new(0, 0, 0)
```

`copycframe`:

```lua
CFrame.new(0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 1)
```

## Notes

- Requires `setclipboard`. If your executor does not provide it, a notification is shown instead.
- A confirmation notification appears once the value has been copied.
