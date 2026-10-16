# walkspeed

Sets your Humanoid's `WalkSpeed` and keeps it applied until you stop it.

## Usage

```text
walkspeed <speed>
unwalkspeed
```

`speed` must be a number.

| Command | Aliases |
| --- | --- |
| `walkspeed` | `ws`, `speed` |
| `unwalkspeed` | `unws`, `unspeed` |

## Examples

```text
walkspeed 16
walkspeed 0.5
walkspeed 13.37
```

```text
unwalkspeed
```

## Notes

- `unwalkspeed` resets your walk speed to the default of `16`.
- The value must be a plain number - `walkspeed me 15` and `walkspeed stop` are invalid.

## Related

- [[noclip]]
- [[fly]]
