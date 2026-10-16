# fly

Gives your character flight. Horizontal direction comes from where you move (keyboard **or** mobile thumbstick) and vertical direction follows your camera - look up to rise, look down to descend. Your speed is read from the Fly floating button's value.

## Usage

```text
fly
unfly
```

| Command | Aliases |
| --- | --- |
| `fly` | `fl` |
| `unfly` | `stopfly` |

## Controls

| Input | Action |
| --- | --- |
| **WASD** / thumbstick | Move horizontally |
| **Camera** | Look up / down to fly up / down |
| **Fly** floating button | Toggle flight on or off |
| **+** floating button | Adjust fly speed (default `50`) |

## Notes

- Requires a spawned character; a notification is shown if none exists.
- Flight only moves while you are holding a movement input, so you will not drift when idle.
- If your character respawns or dies, flight turns off automatically.
- `unfly` stops flight and hides the Fly floating button.

## Related

- [[noclip]]
