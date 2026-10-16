# desync

Desyncs your character from its server-side clone. Your local character and the server's copy of your character move independently, which is useful for bypassing certain checks and traps.

## Usage

```text
desync
undesync
bringdesync
todesync
```

| Command | Aliases | Description |
| --- | --- | --- |
| `desync` | | Start the desync |
| `undesync` | `nodesync` | Stop the desync and resync |
| `bringdesync` | | Move the server clone to your local position |
| `todesync` | | Move the server clone back to the original position |

## Notes

- Backed by Ryvora's `Desync` FOSS module.
- Requires a spawned character.

## Related

- [[copypos]]
