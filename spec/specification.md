# Gadgetizer core specification

A manager assigns apps to devices, and the bootstrapper on each device installs and starts them. This document is what every bootstrapper, every app and every manager keeps to, without exception.

## 1. Terms

| Term | Meaning |
|---|---|
| **manager** | The server that approves devices and assigns an app to each |
| **administrator** | The person who logs in to the manager and approves devices and tools |
| **device** | The unit to which an app is assigned. It has one bootstrapper, and runs one app at a time |
| **bootstrapper** | The part of a device that talks to the manager and installs and starts the app. It stays when the app changes or dies |
| **app** | A program made for one profile, uploaded to the manager |
| **profile** | The name of a kind of device, and of everything the bootstrapper and the app agree on |
| **feature** | The name of something that only some devices of a profile can do |
| **boot** | The bootstrapper starting from the beginning: at power-on, on a restart, and when the app ends |

## 2. Rules

**Trust**

1. The manager is the basis of trust. A device gets apps only after the administrator has approved it.
2. All approved tools of one manager, such as the cli, are trusted equally. If the scope of trust differs, use separate managers.

**Profiles and features**

3. The same profile name means the same thing everywhere. A change that would break existing apps makes a different profile. The same feature name means the same thing within a profile.
4. An app can be used on a device if their profiles are the same and the device has every feature the app requires. The manager only compares the names.
5. A device announces its features, and the manager asks only for what was announced. Everything in this document works without any feature, and no feature or profile changes it. A feature or profile may only delay the start of an app.

**Assigning an app**

6. Only the manager decides which app is assigned to a device: one, or none. It assigns only an app that can be used there.
7. A running app is not replaced by itself. A new assignment takes effect at the next boot, and `restart` makes the device boot again.

**Running an app**

8. On every boot the bootstrapper runs first and finds out the assigned app. If it differs from the installed one, the device installs it. Then it starts the app.
9. If the device cannot find out the assigned app, for whatever reason, or if none is assigned, it starts the installed app. If none is installed, the bootstrapper keeps running until there is an assigned app to install.
10. Only a completely installed app is started.
11. When the app ends or dies, the device boots again.
12. The device ID, the `token` and the record of the installed app are kept by the device itself and survive power-off.

```mermaid
flowchart TD
    boot["boot"] --> ask{"Assigned app<br/>known?"}
    ask -->|"yes, differs from the installed one"| install["install"] --> run["start the app"]
    ask -->|"yes, nothing new to install"| run
    ask -->|"no, but an app is installed"| run
    ask -->|"no app to start yet"| ask
    run -->|"app ends, restart, power"| boot
```

## 3. Connection

- The device opens a WebSocket to the manager's address followed by `/connect`. With `https://` it verifies the issuer and the name in the certificate. `http://` is used only on a trusted network.
- There is one connection per `token`. When a `hello` arrives with a `token` that is already connected, the manager closes the older connection.
- When the connection is lost, the device connects again, at growing intervals.
- The manager sends a WebSocket ping every 30 seconds, and the device answers with a pong. The manager closes a connection on which it has received nothing for 90 seconds, or no `hello` within 10 seconds of connecting. The device also detects a silently lost connection itself.

## 4. Messages

Each text frame is one [JSON-RPC 2.0](https://www.jsonrpc.org/specification) message: a request, an answer, a rejection or a notification.

```json
{"jsonrpc": "2.0", "id": 18, "method": "restart"}
{"jsonrpc": "2.0", "id": 18, "result": {}}
{"jsonrpc": "2.0", "id": 18, "error": {"code": -32601, "message": "unknown method"}}
{"jsonrpc": "2.0", "method": "approved"}
```

- `params` is always an object, and messages are not batched.
- Each side waits for the answer to its request before sending the next one. If requests cross, the manager answers right away; the device may first wait for its own answer.
- The manager waits 20 seconds for an answer.
- Of the messages in this document, one from the device is at most 16 KB and one from the manager at most 1 KB.
- Unknown fields and notifications are ignored.
- Error codes are those of JSON-RPC, plus 1 for an unknown `token` and 2 for a request other than `hello` before approval.

| Message | Direction | Kind |
|---|---|---|
| `hello` | device to manager | request |
| `approved` | manager to device | notification |
| `desired` | manager to device | notification |
| `report` | device to manager | request |
| `restart` | manager to device | request |

The examples below leave out `jsonrpc` and `id`.

```mermaid
sequenceDiagram
    participant D as device
    participant M as manager
    D->>M: hello (who I am, token, boot)
    alt unknown device
        M-->>D: waiting for approval (code, new token)
        Note over D,M: wait
        M->>D: approved (when the administrator approves)
    else approved device
        M-->>D: approved
    end
    M->>D: desired (the assigned app)
    Note over D: install if it differs
    D->>M: report (about to start the app)
    Note over D: app runs
    M->>D: restart
    D-->>M: answer
    Note over D: boot again
    D->>M: hello (new boot)
```

## 5. `hello`: identification and approval

`hello` is the first message on every connection.

```json
{"method": "hello",
 "params": {"protocol": 1, "device": "a0b1c2d3e4f5", "profile": "lamp-ffbbf8f3f10d",
            "from": "bootstrapper", "bootstrapper": "1.0.0",
            "boot": 2914730518, "token": "6f1c0e9b...", "supports": ["settings"]}}
```

| Field | Meaning |
|---|---|
| `protocol` | 1. Raised only for a change that cannot work together with the old version |
| `device` | Device ID, `[A-Za-z0-9._-]`, up to 64 characters. It stays the same when the app changes, and is not a secret |
| `profile` | Name of the profile, `[a-z0-9._-]`, up to 64 characters |
| `from` | Who is connecting: `bootstrapper` or `app` |
| `bootstrapper` | Version of the bootstrapper, for display, up to 32 characters |
| `boot` | A 32-bit random number drawn on every boot. An app uses the number of the boot in which it was started |
| `token` | The secret given by this manager. Left out if there is none |
| `supports` | Names of the features available on this connection. Rule 4 uses those the bootstrapper last announced |

| The device sent | Answer |
|---|---|
| An approved `token` | `{"approved": true}` |
| A `token` waiting for approval | `{"approved": false, "code": "K7QF2M"}` |
| No `token` | `{"approved": false, "code": "K7QF2M", "token": "..."}`. The device is registered and stores the `token` |
| An unknown `token`, or the `token` of another device ID | Error 1. The bootstrapper sends `hello` again without a `token` |

- Before approving, the administrator sees the device ID, the profile and the `code`, and whether that ID is already approved. When the device is approved, the manager sends `approved` if it is connected.
- If an ID that is already approved registers again, its old `token` stays valid until the new one is approved.
- An approved device may announce a new profile. It stays approved.
- An app that connects by itself uses the same `token`, but does not register.

## 6. `desired`: the assigned app

```json
{"method": "desired",
 "params": {"app": {"profile": "lamp-ffbbf8f3f10d", "name": "reading-light", "version": "1.4.1",
                    "size": 2892240, "sha256": "60303ae2..."}}}
```

- The manager sends it when an approved device connects, when a device is approved, and whenever the assignment changes. `app` is `null` if none is assigned.
- If commands are still to be delivered, the manager sends `desired` only after they have been answered. So a device that has received `desired` may start the app.

## 7. Installing

A device installs the assigned app on boot if its `sha256` differs from that of the installed app.

1. If the `profile` is not its own, or the `size` does not fit, it keeps the installed app, reports `failed`, and does not try the same app again.
2. It gets the file with an HTTP `GET` of the manager's address followed by `/app/<sha256>`, with the header `Authorization: Bearer <token>`. The manager answers 401 for a wrong `token`, 403 before approval, and 404 if there is no such file.
3. It reads back what it stored. Only if the SHA-256 matches does it record the app, with its profile, as installed.
4. If anything fails, it reports `failed` and tries again, at growing intervals.
5. Before starting the app, it checks that the assignment has not changed in the meantime.

If the profile recorded with the installed app is no longer the device's own, the device counts as having no installed app.

## 8. `report`: the state of the device

```json
{"method": "report",
 "params": {"state": "waiting",
            "app": {"name": "reading-light", "version": "1.4.0", "sha256": "9f86d081..."},
            "failed": {"sha256": "60303ae2...", "reason": "size"}}}
```

The device sends it when it learns the assigned app and whenever its state changes. The manager answers with `{}`. The device starts the app even if the answer to `starting` does not come. A `report` never contains passwords or the `token`.

| Field | Meaning |
|---|---|
| `state` | `waiting`: no app is being started. `installing`. `starting`: about to start the app. `running`: the app is known to be alive. A device that cannot tell stays in `starting` |
| `app` | The installed app, or `null` |
| `failed` | Only if the assigned app could not be installed: its `sha256`, and the `reason`, which is `profile`, `size`, `download`, `write` or `hash` |

## 9. Commands and `restart`

A request from the manager is a command. Every bootstrapper, and every app that connects by itself, handles `restart`: it answers, and then the device boots again right away, even while an app is running. The profile decides how.

- The manager keeps a command until it is answered, and sends it again when the device reconnects.
- Carrying out any command twice has the same result as once, so the device does not remember past commands.
- A `restart` is done when the device sends a `hello` with a `boot` different from the one at the time of the request. The manager then does not send it again, even if it got no answer.

```mermaid
sequenceDiagram
    participant A as administrator or tool
    participant M as manager
    participant D as device
    Note over D: app 1.4.0 is running
    A->>M: assign app 1.4.1
    M->>D: desired (1.4.1)
    Note over D: 1.4.0 keeps running
    A->>M: restart
    M->>D: restart
    D-->>M: answer
    Note over D: boot again
    D->>M: hello (new boot)
    M-->>D: approved
    M->>D: desired (1.4.1)
    D->>M: report (installing)
    D->>M: GET /app/sha256
    M-->>D: app file
    D->>M: report (starting)
    Note over D: app 1.4.1 is running
```

The diagram leaves out the answers to `report`.

## 10. App package

An app is uploaded to the manager as a zip file that holds `manifest.json` and exactly one other file, the app file.

```json
{"profile": "lamp-ffbbf8f3f10d", "name": "reading-light", "version": "1.4.1",
 "requires": ["settings"]}
```

| Field | Meaning |
|---|---|
| `profile` | Required. Name of the profile the app is made for |
| `name`, `version` | Required. For display, up to 32 characters each |
| `requires` | Names of the features the app cannot do without. Left out if there are none |

- The device receives only the app file. The manager does not look inside it.
- The SHA-256 of the app file identifies the app, whatever its `version`. The same app file can be uploaded for only one profile.
- The manager rejects a package that lacks a required field or does not have exactly one app file. It keeps and displays unknown fields.
