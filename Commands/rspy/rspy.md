# rspy

Remote spy tools for inspecting and modifying other players' characters.

## Usage

```text
cspy       cobalt
rspy       sspy / simplespy
tspy       turtlespy
```

| Command | Aliases | Description |
| --- | --- | --- |
| `cspy` | `cobalt` | Load the Cobalt RemoteSpy (recommended) |
| `rspy` | `sspy`, `simplespy` | Load SimpleSpy |
| `tspy` | `turtlespy` | Load TurtleSpy |

## Notes

- **Cobalt** is recommended for best compatibility and feature set.
- All three commands load the spy via `game:HttpGet` from external GitLab repositories.
- A notification is shown while the spy script is loading.

## Related

- [[dex]]