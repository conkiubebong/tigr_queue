# Module map

## Capabilities

Install `tigr-queue` with `daomai install tigr-queue` and import `queue`. There are no external module dependencies. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Queue strings in insertion order with a fixed maximum capacity | `Queue(capacity)`, `push`, `pop` | `queue/__init__.tg` |
| Detect backpressure or inspect queue occupancy | `push`, `size`, `is_full`, `is_empty` | `queue/__init__.tg` |
| Discard queued work while retaining capacity | `clear` | `queue/__init__.tg` |

Use this queue in single-threaded cooperative code. If empty strings are valid items, check `is_empty()` before `pop()` because an empty queue returns the same string.

See the [usage page](docs/usage.md).

- Distribution/import identifiers: `queue`

## Source ownership

- `queue/__init__.tg`

## Public API

`queue/__init__.tg`: class `Queue`

- `Queue(capacity: int)`
- `clear(self)`
- `is_empty(self)`
- `is_full(self)`
- `pop(self)`
- `push(self, value: str)`
- `size(self)`

## Dependencies

- No import edges found.
