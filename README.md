# wayland

The Wayland wire protocol for Foundation programs, without libwayland: requests and events are
encoded and decoded here, and the connection is a Unix socket from the `linux` package. It fits a
program that runs its own event loop and speaks a handful of interfaces it knows by heart.

| Part | Names |
| --- | --- |
| Connecting | `Connect`, `FromDescriptor`, `SessionSocket` |
| Requests | `NewRequest`, `Request.U32`, `I32`, `Fixed`, `Text`, `Array`, `Pass`, `Connection.Send` |
| Events | `Connection.Read`, `Connection.Roundtrip`, `ArgsOf`, `Args.U32`, `I32`, `Fixed`, `Text`, `NullableText`, `Array` |
| Descriptors | `Request.Pass` sends one, `Connection.TakeDescriptor` takes the ones that came |
| Registry | `GetRegistry`, `GlobalOf`, `RemovedGlobal`, `NewGlobals`, `Bind` |

Object 1 is the display. `Connection.NewId` gives the id for every object the program creates, and
ids are not reused. `Read` returns the whole events the socket holds; watch `Descriptor()` with a
poller to call it when there is something to read. `Roundtrip` sends `wl_display.sync` and waits for
its answer, returning every other event that came with it. A protocol error ends a read with
`Error.Protocol` and leaves the compositor's message in `Connection.Problem`.

Descriptors that come with events wait in order for `TakeDescriptor`; the ones no event took are
closed at the next read.

## Use

```
dependency wayland ^0.1.2 registry foundation
```

```foundation
import wayland

fn seatVersion() u32 {
    const reached = wayland.Connect(wayland.SessionSocket(), 2000) else {
        return 0
    }
    var connection = reached
    const registry = wayland.GetRegistry(&connection) else {
        return 0
    }
    const answered = connection.Roundtrip(2000) else {
        return 0
    }
    var events = answered
    var globals = wayland.NewGlobals()
    while events.Len() > 0 {
        match events.Dequeue() {
            Some(event): match wayland.GlobalOf(event, registry) {
                Some(found): globals.Add(found)
                None: {}
            }
            None: {}
        }
    }
    match globals.Find("wl_seat") {
        Some(found): found.Version
        None: 0
    }
}
```

`WAYLAND_TEST_SOCKET` set to a compositor's socket makes the tests also talk to it.

## License

MIT OR Apache-2.0.
