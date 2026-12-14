# tigr-queue

Bounded FIFO queue of strings with explicit backpressure for cooperative Tigr workers. Written in Tigr, with no dependencies and no OS threads. Declared for Windows x64 and Linux x64.

## Install

```
daomai install tigr-queue
```

## Quick start

```tigr
from queue import Queue


def main() -> None:
    q = Queue(16)
    q.push("task-1")
    q.push("task-2")
    while not q.is_empty():
        print(q.pop())


main()
```

## Imports

| Import | Gives | Page |
|---|---|---|
| `queue` | `Queue`: bounded, non-blocking FIFO | [Using the queue](queue/docs/usage.md) |

Full index: [queue/docs/README.md](queue/docs/README.md). Licence: [MIT](queue/LICENSE-MIT).
