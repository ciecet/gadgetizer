# Profiles

## Contents

A profile covers everything that would break existing apps if it were different, and nothing else.

| Write | Do not write |
|---|---|
| The hardware, or the OS environment the app relies on | The version of the bootstrapper |
| The form of the app file, and the space the app may and may not use | Values internal to the bootstrapper, such as the reconnect interval |
| How the app is started, and how the app itself makes the device boot again | The Wi-Fi and the manager's address for the first connection |
| How `restart` is received while the app is running, including what the app has to do, if anything | Passwords and the `token` |
| How settings are handed to the app, and how the app changes them | |
| Memory and storage formats shared by the bootstrapper and the app | |

Document the following with the profile. The hash in its name does not cover them.

- How the device clears the installed app record across boots on replacement or removal, and whether it keeps a copy for reuse
- What the bootstrapper can recover if power fails during installation. Recovery of files is best effort. Neither a cached copy nor a partial installation qualifies as an installed app
- How an app package is built
- How the device ID is made
- How the bootstrapper is first put on the device, and how it is replaced. An updater app is one way
- Its features and what they mean, which holds only within the profile. No feature name is reserved at present. Only the bootstrapper lists device features in `hello.supports`. Software behavior such as handling a `changed` notification is outside this list

## Settings table

If an upper layer does not have a value, the one below is used.

| Layer | Contents | Written by |
|---|---|---|
| update | Values not yet moved to base | The app and the bootstrapper |
| base | The values that have been set | Only the bootstrapper |
| const | Defaults put in at build time | The build |
| empty value | The value when no layer has one | |

```mermaid
flowchart TB
    manager["manager"] -->|"sync response"| update
    app["app"] -->|"changes a value"| update
    subgraph table["settings table on the device"]
        update["update"] -->|"moved before the app starts"| base["base"]
        const["bootstrapper's const"]
    end
    update --> merged["merged values"]
    base --> merged
    const --> merged
    merged -->|"handed over"| app
    merged -->|"first sync on each connection"| manager
```

- Before starting the app, the bootstrapper writes update into base, and then clears update. Connection keys are the exception (see [optional.md](optional.md)).
- The bootstrapper and the app each have their own const.
- The profile must allow the full state and settings to fit in the first `sync` request (16 KB including the JSON-RPC envelope).
- When several keys are written at once, either all of them are written or none.
- A value equal to the one in the layer below may be left out.
- A value cannot be deleted.
- The bootstrapper hands the whole table to the app. The profile decides whether the `token` is kept in it.

## Name

The recommended form is `<name>-<12 characters of hash>`. The hash covers the contents in the table above.

1. Write the profile using only objects, arrays, strings, integers, `true` and `false`. Integers are smaller than ±2^53, and object keys are ASCII. `name` is `[a-z0-9._-]`, up to 51 characters.
2. Write it as JSON in the form of [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785): sorted keys, no whitespace, UTF-8.
3. Take the first 12 characters of the SHA-256 in lowercase hexadecimal.

```
{"app":{"offset":524288,"size":1048576},"flash":2097152,"name":"lamp","note":"부엌","parts":["b","a"],"tls":true}
→ lamp-ffbbf8f3f10d
```

## Recommendations

- **Let the app receive `restart` right away as well.** If the hardware can run only one program at a time, the profile supplies a library that takes care of the connection, `restart` and logs. It can reboot on `changed` to let the bootstrapper sync.
- **Show the `code`** while waiting for approval, if the device has a screen.
- **Turn on the watchdog,** if there is one.
- **If the app keeps dying, wait before starting it.** After three deaths in a row, each within 10 seconds of starting, wait 3 seconds, and then 1.5 times longer each time, up to 1 hour. Stay connected while waiting, and install a newly assigned app right away.
- **If the bootstrapper keeps dying, check the installed app record.** After three deaths in a row, start the recorded app only if it is complete and matches this profile. Try the bootstrapper again when that app ends.
- **Waking from sleep does not have to count as a boot,** up to 10 times in a row. Then the device checks the assigned app.

## Default values

A profile may set others.

| Item | Value |
|---|---|
| Reconnect interval | Starts at 10 seconds, grows by 1.5 times, at most 60 seconds |
| When the bootstrapper falls back to offline operation | No answer or progress for 20 seconds after starting to connect |
| When a connection counts as lost | Nothing received for 90 seconds |
| Time to wait for an answer to a request | 20 seconds. For `starting` it is 5 seconds |
| When a download of an app file counts as failed | No data for 30 seconds |

## Arrangements

```mermaid
flowchart LR
    manager["manager"]
    subgraph s1["board that connects by itself"]
        b1["bootstrapper"] --> a1["app"]
    end
    subgraph pc["computer with boards plugged in"]
        subgraph dock["dock"]
            h["bootstrapper,<br/>part on the computer"]
        end
    end
    subgraph s2["board plugged into the computer"]
        o["bootstrapper,<br/>part on the board"] --> a2["app"]
    end
    subgraph s3["computer with virtual devices"]
        b3["bootstrapper"] --> a3["app"]
        b4["bootstrapper"] --> a4["app"]
    end
    manager <--> b1
    manager <--> h
    h <-->|"USB"| o
    manager <--> b3
    manager <--> b4
```

### Boards plugged into a computer

- The device is the board, not the computer.
- The device ID, the `token`, the record of the installed app and the settings are kept on the board, and nothing on the computer. The board stays the same device when it is plugged into another computer.
- The dock is a program on the computer that decides which bootstrapper to run for each board. The part of a bootstrapper that runs on the computer is a module of the dock. Changing one module does not stop the others.

### Virtual devices

- Linux and Android devices are virtual devices, which run as programs on an OS. One computer can have several, each with its own device ID and `token`.
- A profile that takes charge of a whole computer can be made separately.
- When the app changes, the previous app and its data are kept as cached copies, 5 by default. The number can be changed in the settings. Beyond it, the less important and then the older ones are deleted first, but never the running app.
- The importance of an app is 3 unless stated, and higher means more important. An updater app has 1.
