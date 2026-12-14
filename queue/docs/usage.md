# Using the queue

Install with `daomai install tigr-queue`, then import `Queue` from `queue`.

## Create a queue

`Queue(capacity)` needs a capacity greater than zero. Anything else raises `ValueError`.

```tigr
from queue import Queue


def main() -> None:
    try:
        Queue(0)
    except ValueError as error:
        print(error)    # queue capacity must be positive


main()
```

## Backpressure

`push` returns `False` and leaves the queue unchanged when it is full. Check the result: the refused value is not stored anywhere. Make room with `pop`, then push again.

```tigr
from queue import Queue


def main() -> None:
    q = Queue(2)
    jobs: list[str] = ["a", "b", "c", "d", "e"]
    for job in jobs:
        if not q.push(job):
            print("full, running " + q.pop())
            q.push(job)
    while not q.is_empty():
        print("running " + q.pop())


main()
```

The jobs run in the order `a` to `e`.

## Empty queue and empty strings

`pop` returns `""` when nothing is waiting. `""` is also a value you can push, so if your data can contain it, test `is_empty()` before `pop()` instead of testing the result.

```tigr
from queue import Queue


def main() -> None:
    q = Queue(4)
    q.push("")
    q.push("last")
    while not q.is_empty():
        print("[" + q.pop() + "]")    # [] then [last]


main()
```

## API

| Call | Result |
|---|---|
| `Queue(capacity: int)` | new empty queue; `ValueError` when `capacity <= 0` |
| `q.push(value: str) -> bool` | appends the value; `False` when full |
| `q.pop() -> str` | removes and returns the oldest value; `""` when empty |
| `q.size() -> int` | number of values waiting |
| `q.is_empty() -> bool` | `True` when `size()` is 0 |
| `q.is_full() -> bool` | `True` when `size()` has reached the capacity |
| `q.clear() -> None` | discards the waiting values; the capacity stays |
| `q.capacity` | the capacity given at creation |

The other fields of `Queue` (`values`, `head`) are its internal storage. Use the methods.
