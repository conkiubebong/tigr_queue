# tigr-queue documentation

- [Using the queue](usage.md): creating a queue, backpressure, empty values, API reference.

The queue holds `str` values, first in, first out, up to a capacity fixed when it is created. No call blocks: a full queue refuses the value and an empty queue returns `""`.

It is single-threaded. Use it between cooperating parts of one thread, not to pass values between OS threads.

## Platforms

The release declares Windows x64 and Linux x64. Other targets have not been verified.

## Where the code is

The [module map](../MODULE_MAP.md) lists the source file and its public names.
