# Gadgetizer core specification

## 1. Terms

| Term | Meaning |
|---|---|
| **device** | The unit to which an app is assigned. It has one bootstrapper, and runs one app at a time |
| **profile** | The name of a kind of device, and of everything the bootstrapper and the app agree on |
| **feature** | A addandum to the profile defined within the profile |
| **bootstrapper** | The part of a device that talks to the manager and installs and starts the app for a profile. |
| **app** | A program made the bootstrapper installs from the manager |
| **manager** | The server that manages devices and assigns an app to each |
| **administrator** | The only people who log in to the manager and approve devices and tools |

## 2. Rules

**Trust**

1. Token based trust between a device and a manager is made upon the administrator approves it.
1. All approved cli tool behaves on behalf of administrator.

**Profiles and features**

1. An device has a profile at a time.
1. A profile is identified by its name. The same profile name shares the same h/w baseline specification, and the bootstrapper and app is regarded running in the environment defined by the profile. A change that would break existing apps makes a different profile.
1. The same feature name means the same thing within a profile. The feature name can be arbitrary string except for reserved ones.
1. An app can be used on a device if their profiles are the same and the device has every feature the app requires. The manager only compares the names.

**Assigning an app**

1. Only the manager assigns an app to a device: one that can be used there, or none.
1. Any app with different profile is considered 'none'.

**Running an app**

1. On every boot the bootstrapper runs first and finds out the assigned app. If its hash value differs from that of the installed one, the device installs it. Then it starts the app.
1. If the assigned app is none, do not start the app.
1. If the device cannot find out the assigned app, it starts the installed app only if its profile mathes with bootstrapper.
1. If there're no app to run, the bootstrapper keeps running until there is an assigned app to install.
1. Only a completely installed app is started.
1. When the app ends or dies, the device restarts again.
1. The device ID, the `token` and the record of the installed app are kept by the device itself and survive power-off.

```mermaid
flowchart TD
    boot["boot"] --> ask{"Assigned app<br/>known?"}
    ask -->|"yes, already installed"| run["start the app"]
    ask -->|"yes, differs from the installed one"| install["install"]
    ask -->|"yes, none"| wait["wait"]
    ask -->|"no"| old{"An app<br/>installed?"}
    install -->|"done"| run
    install -->|"failed"| old
    old -->|"yes"| run
    old -->|"no"| wait
    wait -->|"changed, approved, connected again, time to retry"| ask
    run -->|"app ends, restart, power"| boot
```

## 3. Connection

- The bootstrapper opens a WebSocket to the manager's address followed by `/connect`. With `https://` it verifies the issuer and the name in the certificate. `http://` is used only on a trusted network.
- There is one connection per `token`. The manager closes the older one.
- When the connection is lost, the device connects again, at growing intervals.
- the device receives nothing for a time set by the profile, it treats the connection as lost and connects again.
The manager sends a WebSocket ping every 30 seconds, and the device answers with a pong. The manager closes a connection on which it has received nothing for 90 seconds, or no `hello` within 10 seconds of connecting. If the device receives nothing for a time set by the profile, it treats the connection as lost and connects again.

## 4. Messages

Each text frame is one [JSON-RPC 2.0](https://www.jsonrpc.org/specification) message.

```json
{"jsonrpc": "2.0", "id": 18, "method": "restart"}
{"jsonrpc": "2.0", "id": 18, "result": {}}
{"jsonrpc": "2.0", "id": 18, "error": {"code": -32601, "message": "unknown method"}}
{"jsonrpc": "2.0", "method": "approved"}
```

- `params` is always an object, and messages are not batched.
- Each side waits for the answer to its request before sending the next one. If requests cross, the manager answers right away; the device may first wait for its own answer.
- The manager waits 20 seconds for an answer.
- In this document, a message from the device is at most 16 KB and one from the manager at most 8 KB.
- Unknown fields and notifications are ignored.
- Error codes are those of JSON-RPC, plus 1 for an unknown `token` and 2 for a request other than `hello` before approval.

| Message | Direction | Kind |
|---|---|---|
| `hello` | device to manager | request |
| `approved` | manager to device | notification |
| `desired` | device to manager | request |
| `changed` | manager to device | notification |
| `report` | device to manager | request |
| `settingsDone` | device to manager | request |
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
    D->>M: desired
    M-->>D: the assigned app
    Note over D: install if it differs
    D->>M: report (about to start the app)
    Note over D: app runs
```

## 5. `hello`

`hello` is the first message on every connection.

```json
{"method": "hello",
 "params": {"protocol": 1, "device": "a0b1c2d3e4f5", "profile": "lamp-ffbbf8f3f10d",
            "from": "bootstrapper", "bootstrapper": "1.0.0",
            "boot": 2914730518, "token": "6f1c0e9b...", "supports": ["dimmer"]}}
```

| Field | Meaning |
|---|---|
| `protocol` | 1. Raised only for a change that cannot work together with the old version |
| `device` | Device ID, `[A-Za-z0-9._-]`, up to 64 characters. It stays the same when the app changes |
| `profile` | Name of the profile, `[a-z0-9._-]`, up to 64 characters |
| `from` | Who is connecting: `bootstrapper` or `app` |
| `bootstrapper` | Version of the bootstrapper, for display, up to 32 characters |
| `boot` | A 32-bit random number drawn on every boot. An app uses the number of the boot in which it was started |
| `token` | The secret given by this manager, if any |
| `supports` | Names of the features the device has. Sent only by the bootstrapper |

| The device sent | Answer |
|---|---|
| An approved `token` | `{"approved": true}` |
| A `token` waiting for approval | `{"approved": false, "code": "K7QF2M"}` |
| No `token` | `{"approved": false, "code": "K7QF2M", "token": "..."}`. The device is registered and stores the `token` |
| An unknown `token`, or the `token` of another device ID | Error 1. The bootstrapper sends `hello` again without a `token` |

- Before approving, the administrator sees the device ID, the profile and the `code`, and whether that ID is already approved. When the device is approved, the manager sends `approved` if it is connected.
- If an ID that is already approved registers again, its old `token` stays valid until the new one is approved.
- An approved device stays approved when it announces a new profile.
- An app may also connect, with the same `token`. It does not register.

## 6. `desired`

The device asks for what the manager wants of it.

```json
{"method": "desired"}
{"result": {"app": {"profile": "lamp-ffbbf8f3f10d", "name": "reading-light", "version": "1.4.1",
                    "size": 2892240, "sha256": "60303ae2..."}}}
```

- `app` is `null` if none is assigned.
- `settings` holds the settings to change, if any (section 9).
- The bootstrapper asks on every boot, once it is approved.
- When the answer would be different from before, the manager sends the notification `changed`, whoever is connected. The device decides when to ask again. A bootstrapper that is waiting asks right away.

## 7. Installing

1. It checks that the `size` fits.
2. It gets the file with an HTTP `GET` of the manager's address followed by `/app/<sha256>`, with the header `Authorization: Bearer <token>`. The manager answers 401 for a wrong `token`, 403 before approval, and 404 if there is no such file.
3. It reads back what it stored. If the SHA-256 matches, it records the app and its profile as installed.
4. If anything fails, it reports `failed` and goes on as if it could not find out the assigned app. If no app is installed, it tries again at growing intervals. Otherwise it tries again at the next boot.
5. If `changed` arrived in the meantime, it asks for `desired` again before starting the app.

An installed app whose recorded profile is not the device's own counts as not installed.

## 8. `report`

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
| `settings` | The settings the bootstrapper knows, in its first `report` after boot (section 9) |
| `failed` | Only if the assigned app could not be installed: its `sha256`, and the `reason`, which is `size`, `download`, `write` or `hash` |

## 9. Settings

Settings are keys with string values. The profile decides how they are stored, how they are handed to the app, and how the app changes them.

- A key is `[a-z0-9_]`, up to 64 characters. Apps with the same profile use the same key with the same meaning.
- The bootstrapper's keys start with `bs_`, or are the connection keys in [optional.md](optional.md). The app may read them but does not redefine them.

The manager keeps the changed values and gives them in the answer to `desired`. When the device has stored them, it sends `settingsDone`.

```json
{"result": {"app": null, "settings": {"id": 7, "values": {"brightness": "80", "title": ""}}}}
{"method": "settingsDone", "params": {"id": 7}}
```

```mermaid
sequenceDiagram
    participant A as administrator
    participant M as manager
    participant D as device
    A->>M: brightness = 80
    M->>D: changed
    Note over D: now by the app, or after the next boot by the bootstrapper
    D->>M: desired
    M-->>D: settings 7
    Note over D: store
    D->>M: settingsDone 7
    M-->>D: answer
```

- `id` grows with every change. `settingsDone` ends all changes up to its `id`, and the manager does not keep the values in sync afterwards.
- If any value cannot be stored, the device stores none and adds `"error": "reason"` to `settingsDone`.
- The bootstrapper stores them before starting the app, so that app already uses them. An app that stores them may use them right away.

In `report`, the bootstrapper gives the stored values and its own defaults. The app does not report them, so a value that the app changed appears at the manager after the next boot. For a key ending in `password` or `token`, `true` is sent instead of a value that is not empty.

## 10. `restart`

Every bootstrapper, and every app that connects by itself, handles `restart`: it answers, and then the device boots again right away, in the way the profile decides.

- The manager keeps it until it is answered, and sends it again when the device reconnects.
- It is done when the device sends a `hello` with a `boot` different from the one at the time of the request. The manager then does not send it again.

```mermaid
sequenceDiagram
    participant A as administrator or tool
    participant M as manager
    participant D as device
    Note over D: app 1.4.0 is running
    A->>M: assign app 1.4.1
    M->>D: changed
    Note over D: 1.4.0 keeps running
    A->>M: restart
    M->>D: restart
    D-->>M: answer
    Note over D: boot again
    D->>M: hello (new boot)
    M-->>D: approved
    D->>M: desired
    M-->>D: app 1.4.1
    D->>M: report (installing)
    D->>M: GET /app/sha256
    M-->>D: app file
    D->>M: report (starting)
    Note over D: app 1.4.1 is running
```

## 11. App package

An app is uploaded to the manager as a zip file that holds `manifest.json` and exactly one other file, the app file.

```json
{"profile": "lamp-ffbbf8f3f10d", "name": "reading-light", "version": "1.4.1",
 "requires": ["dimmer"]}
```

| Field | Meaning |
|---|---|
| `profile` | Required. Name of the profile the app is made for |
| `name`, `version` | Required. For display, up to 32 characters each |
| `requires` | Names of the features the app cannot do without, if any |
| `settings` | List of the settings the app reads, if any. The manager only displays it, and other keys can also be set |

- The device receives only the app file. The manager does not look inside it.
- The SHA-256 of the app file identifies the app, whatever its `version`. The same app file can be uploaded for only one profile.
- The manager rejects a package that lacks a required field or does not have exactly one app file. It keeps and displays unknown fields.

```json
{"settings": [
  {"key": "brightness", "description": "Brightness, 0 to 100", "default": "80"},
  {"key": "album_url", "description": "Address to fetch photos from", "required": true}]}
```

| Field | Meaning |
|---|---|
| `key` | Required. The bootstrapper's keys are not listed |
| `description` | What it is and what values it takes |
| `default` | The value the app uses if none is set |
| `required` | `true` if the app cannot do its job when the value is empty |
| `live` | `true` if the app uses a new value without booting again |


