# Making a profile

This file covers what to decide when making a profile. What every profile keeps to is in [specification.md](specification.md). The actual contents of each profile go in that profile's folder, not in this one.

## What belongs in a profile

A profile covers everything that would break existing apps if it were different, and nothing else. For a special case, make a separate profile. A feature is something that only some devices of the profile can do and that installing software cannot provide; what all of them can do belongs in the profile.

## What is left to the profile

- **How an app is built.** What it is built with does not matter, as long as an app package comes out. The manager looks only at the form of the package.
- **How the bootstrapper is replaced.** The manager does not manage it. An updater app, which is assigned like any other app and replaces the bootstrapper, is one way. It may also change the profile.

## What to write in a profile

This table helps to tell what would break existing apps if it were different.

| Write | Do not write |
|---|---|
| The hardware, or the OS environment the app relies on | The version of the bootstrapper |
| The form of the app file, and the space the app may and may not use | Values internal to the bootstrapper, such as the reconnect interval |
| How the app is started, and how the app itself makes the device boot again | The Wi-Fi and the manager's address for the first connection |
| How `restart` is received while the app is running, including what the app has to do, if anything | Passwords and the `token` |
| How settings are handed to the app, and how the app changes them | |
| Memory and storage formats shared by the bootstrapper and the app | |

Also decide the following and document it in the profile's folder. Apps do not rely on these, so they are not part of the profile's name.

- How the device ID is made
- How the bootstrapper is first put on the device, and how it is replaced
- Which features are available

## The name of a profile

The recommended form is `<name>-<12 characters of hash>`. Changing the contents of the profile then changes the name automatically, which prevents the mistake of leaving the name as it was. The hash covers everything written in the profile.

1. Write the profile using only objects, arrays, strings, integers, `true` and `false`. Integers are smaller than ±2^53, and object keys are ASCII. The name without the hash goes in `name`: `[a-z0-9._-]`, up to 51 characters.
2. Write it as JSON with sorted keys and no whitespace, leaving characters as UTF-8. The result is the same as [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785).
3. Take the SHA-256 in lowercase hexadecimal and use the first 12 characters.

The example contains Korean text on purpose, to check the UTF-8 handling.

```
{"app":{"offset":524288,"size":1048576},"flash":2097152,"name":"lamp","note":"부엌","parts":["b","a"],"tls":true}
→ lamp-ffbbf8f3f10d
```

## Recommendations

Do these if you can. A device that does not do them still meets the specification.

- **Let the app receive `restart` right away as well.** If the hardware can run only one program at a time, the profile supplies a library. The library takes care of the connection, `restart` and logs, and the app just calls it.
- **Show the `code`.** A device with a screen shows it while waiting for approval.
- **Revive an app that hangs.** Turn on the watchdog if there is one.
- **If the app keeps dying, wait before starting it.** After three deaths in a row, each within 10 seconds of starting, wait 3 seconds, and then 1.5 times longer each time, up to 1 hour. Stay connected while waiting, and install a newly assigned app right away.
- **If the bootstrapper keeps dying, run the app anyway.** After three deaths in a row, start the app, and try the bootstrapper again when that app ends.
- **Waking from sleep does not have to count as a boot.** The app continues without asking the manager on every wake-up. This is limited to 10 times in a row, after which the device checks.

## Default values

A device uses these values unless its profile has a reason to set others.

| Item | Value |
|---|---|
| Reconnect interval | Starts at 10 seconds, grows by 1.5 times, at most 60 seconds |
| When the assigned app counts as impossible to find out | No answer or progress for 20 seconds after starting to connect |
| When a connection counts as lost | Nothing received for 90 seconds |
| Time to wait for an answer to a request | 20 seconds. For `starting` it is 5 seconds |
| When a download of an app file counts as failed | No data for 30 seconds |

## Where the parts run

The bootstrapper and the app are arranged in different ways. The manager treats all of them the same.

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

## Boards plugged into a computer

- A board without Wi-Fi is treated as if it had it. Even if the computer provides the network, the device is the board.
- The computer remembers nothing about the board. The device ID, the `token`, the record of the installed app and the settings are kept on the board. So it is the same device wherever it is plugged in, and does not have to be paired again.
- The dock is a program on the computer that runs the bootstrappers for the boards plugged into it. It only decides which bootstrapper to run. The part of a bootstrapper that runs on the computer is a module of the dock. Changing just the module fully changes the bootstrapper functions of that board. Changing one module does not stop the others.
- The interface between the part that runs on the computer and the dock belongs in `dock/`, not in this specification.

## Virtual devices

- A virtual device is a device that runs as a program on an OS. Linux and Android devices are virtual devices. One computer can have several, each with its own device ID and `token`, approved and running separately.
- A profile that takes charge of a whole computer can be made separately.
- When the app changes, the previous app and its data are kept. When there are more than a set number, the less important and older ones are deleted first. The running app is the most important and is not deleted.
- The number to keep can be changed in the settings and is 5 by default. The importance of an app is 3 unless stated, and higher means more important. An updater app has 1.
