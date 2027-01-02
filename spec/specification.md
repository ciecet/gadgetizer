# Gadgetizer core specification

## 1. Terms

| Term | Meaning |
|---|---|
| **device** | The unit to which an app is assigned. It has one bootstrapper, and runs one app at a time |
| **profile** | The name of a kind of device, and of everything the bootstrapper and the app agree on |
| **feature** | An additional device capability defined by its profile |
| **bootstrapper** | The part of a device that talks to the manager and installs and starts the app for a profile. |
| **app** | A program the bootstrapper installs and starts |
| **manager** | The server that manages devices and assigns an app to each |
| **administrator** | A person who manages devices and approves devices and tools |

## 2. Rules

**Trust**

1. The manager trusts a device token once an administrator approves the device.
1. Every approved tool acts on behalf of the administrator with the same authority.

**Profiles and features**

1. A device has one profile at a time.
1. A profile is identified by its name. The same profile name shares the same h/w baseline specification, and the bootstrapper and app is regarded running in the environment defined by the profile. A change that would break existing apps makes a different profile.
1. The same feature name means the same thing within a profile. The feature name can be arbitrary string except for reserved ones.
1. An app can be used on a device if their profiles are the same and the device has every feature the app requires. The manager only compares the names.

**Assigning an app**

1. Only the manager assigns an app to a device: one that can be used there, or none.
1. The manager checks the profile and `supports` from the bootstrapper's `hello` against the manifest. If the assigned app no longer fits, the manager treats the assignment as none. An app's `hello` does not change `supports`.

**Running an app**

1. On every boot the bootstrapper runs first. It calls `sync` to find out what to change before starting the app.
1. When `sync` returns a different app or `app: null`, the device clears the installed app record before attempting installation or restarting. The old app stays unavailable for launch across power loss and offline boots. The profile may keep its files for reuse if the manager assigns it again.
1. If the manager cannot be reached, the bootstrapper starts the installed app only if its recorded profile matches. The device receives no manifest and does not check `requires`.
1. Only a completely installed app is started. Without one, the bootstrapper waits for an assignment or retries a failed installation.
1. When the app ends or dies, the device boots again.
1. The device ID, the `token` and the record of the installed app are kept by the device itself and survive power-off.

```mermaid
flowchart TD
    boot["boot"] --> sync{"sync"}
    sync -->|"different app or null"| clear["clear installed app record"]
    clear -->|"different app"| install["install and verify"]
    clear -->|"null"| sync
    install -->|"success"| save["record installed app"]
    save --> sync
    install -->|"failure: report waiting and error"| sync
    sync -->|"settings only"| apply["apply settings"]
    apply --> sync
    sync -->|"nothing pending or offline"| ready{"An app installed<br/>for this profile?"}
    ready -->|"yes"| run["start the app"]
    ready -->|"no"| wait["wait"]
    wait -->|"changed, approved, reconnected or time to retry"| sync
    run -->|"app ends, restart, power"| boot
```

## 3. Connection

- The bootstrapper opens a WebSocket to the manager's address followed by `/connect`. With `https://` it verifies the issuer and the name in the certificate. `http://` is used only on a trusted network.
- There is one connection per `token`. The manager closes the older one.
- When the connection is lost, the device connects again, at growing intervals.
- The manager sends a WebSocket ping every 30 seconds, and the device answers with a pong. The manager closes a connection on which it has received nothing for 90 seconds, or no `hello` within 10 seconds of connecting. If the device receives nothing for a time set by the profile, it treats the connection as lost and connects again.

## 4. Messages

Each text frame is one [JSON-RPC 2.0](https://www.jsonrpc.org/specification) message.

```json
{"jsonrpc": "2.0", "id": 18, "method": "restart"}
{"jsonrpc": "2.0", "id": 18, "result": {}}
{"jsonrpc": "2.0", "id": 18, "error": {"code": -32601, "message": "unknown method"}}
{"jsonrpc": "2.0", "method": "approved"}
```

- When present, `params` is an object. Messages are never batched.
- Each side waits for the answer to its request before sending the next one. If requests cross, the manager answers right away; the device may first wait for its own answer.
- The manager waits 20 seconds for an answer.
- In this document, a message from the device is at most 16 KB and one from the manager at most 8 KB.
- Unknown fields and notifications are ignored.
- Error codes are those of JSON-RPC, plus 1 for an unknown `token` and 2 for a request other than `hello` before approval.

| Message | Direction | Kind |
|---|---|---|
| `hello` | device to manager | request |
| `approved` | manager to device | notification |
| `sync` | device to manager | request |
| `changed` | manager to device | notification |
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
    D->>M: sync (waiting, no app installed, all settings)
    M-->>D: app to install
    D->>M: sync (installing, no app installed)
    M-->>D: empty result
    Note over D: install and verify
    D->>M: sync (installed app, starting)
    M-->>D: empty result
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
- An app may also connect with the same `token` to handle `restart` and, optionally, logs and changes. It does not register or declare features. The bootstrapper can do all synchronization without help from the app.

## 6. `sync` and `changed`

The device owns its state. Only the device calls `sync`. Both directions use the same syntax for `app` and `settings`. In `params` they describe what the device has. In `result` they describe what the manager asks it to change.

```json
{"method": "sync", "params": {"state": "waiting", "app": null, "settings": {"brightness": "60"}}}
{"result": {"settings": {"brightness": "80"}}}
{"method": "sync", "params": {"settings": {"brightness": "75"}}}
{"result": {}}
```

Here the device adjusted the requested brightness to 75. The manager records 75 and the request is complete.

### On each connection

1. After approval the bootstrapper calls `sync` with its current `state`, installed `app` and **all** settings, including defaults. Send `settings: {}` if there are none. The first call on a new connection always gives a full snapshot, even within the same boot.
2. The manager records the snapshot, checks the assignment and pending edits (section 9), and returns any changes to make. Only the device can update the reported state.
3. Later calls include only local changes and the actual results of requested changes. The manager merges these into its record. Omitted fields stay as they were. An empty request asks for changes. A successful JSON-RPC response confirms receipt.
4. On reconnect, the manager checks the assignment and outstanding edits against the new snapshot, even if the previous response was lost.

### Completing changes

- The manager can send `app` and `settings` together. Each can have one request in progress. The manager waits for the installed app or for all requested settings keys before sending another request of that kind. The other field can proceed independently.
- The device returns each result as soon as it is ready, even if the value stayed the same. While `state` is `installing`, `app: null` reports progress and leaves the app request open.
- An empty result `{}` means the manager has no further changes to send now. Sync finishes when the result is empty, the device has reported all results and no notification or local change still needs attention.
- Before launching, the bootstrapper sends `starting` and finishes sync. If there is no installed app, it waits in `waiting`. If sync times out, the offline rule in section 2 applies.

### `changed`

When there is a new assignment or a settings edit, the manager notifies the connected device. The notification alone leaves the installed app record intact. Only a `sync` response carries the change.

```json
{"method": "changed"}
```

- A waiting bootstrapper calls `sync` right away. If a notification arrives during a call or installation, call again before starting or waiting. Several notifications can lead to one call.
- An app can handle `restart` and logs without implementing `sync`. On `changed` it can restart the device to let the bootstrapper handle the changes. If an app connects with changes pending, the manager sends `changed` again.
- An app that can supply the same full snapshot on its first call may use `sync` itself. It can apply settings directly or restart to let the bootstrapper handle them. On an app change (including `app: null`), the device clears the installed app record before restarting. The profile decides how the app and bootstrapper coordinate this.

## 7. App changes

The manager owns the assignment. The device reports what is installed. The manager compares them by profile and SHA-256. When they match or both are absent, it omits `app`. Otherwise it sends the assigned app or `null` to uninstall, unless installation is in progress or a retry is pending.

Here the manager replaces version 1.4.0 and changes brightness at the same time. The device returns the stored brightness while installation is still in progress. The examples below alternate `params` and `result`, device first.

```json
{"state": "waiting", "app": {"name": "reading-light", "version": "1.4.0", "sha256": "9f86d081..."},
 "settings": {"brightness": "60"}}
{"settings": {"brightness": "80"}, "app": {"profile": "lamp-ffbbf8f3f10d", "name": "reading-light",
 "version": "1.4.1", "size": 2892240, "sha256": "60303ae2..."}}
{"settings": {"brightness": "80"}, "state": "installing", "app": null}
{}
{"state": "starting", "app": {"name": "reading-light", "version": "1.4.1", "sha256": "60303ae2..."}}
{}
```

1. The bootstrapper clears the installed app record in persistent storage, then checks that the `size` fits. If it fits, it sends `installing` with `app: null`.
2. It reuses a local copy or gets the file with an HTTP `GET` of the manager's address followed by `/app/<sha256>`, with the header `Authorization: Bearer <token>`. The manager answers 401 for a wrong `token`, 403 before approval, and 404 if there is no such file.
3. It reads back what it stored. If the SHA-256 matches, it records the app and its profile as installed and sends the installed `app`.
4. On failure, it leaves the record empty and sends `waiting` with `app: null` and `errors.app` set to `size`, `download`, `write` or `hash`.

For example, if verification fails, even an offline reboot leaves the bootstrapper waiting.

```json
{"state": "waiting", "app": null, "errors": {"app": "hash"}}
{}
```

The manager records the failure against the hash it sent. It omits that hash from the response and subsequent changes until the bootstrapper requests a retry with an empty `sync` or reconnects. The bootstrapper retries at growing intervals. A new assignment takes effect right away. To run the previous app again, the manager must assign it again.

On receiving `app: null`, the bootstrapper makes the old app unavailable for launch and reports `app: null`. It need not erase the files.

```json
{}
{"app": null}
{"app": null, "state": "waiting"}
{}
```

An app recorded for another profile counts as absent. Recovery after power loss during installation is best effort and depends on the profile.

## 8. Device state

| Field | Meaning |
|---|---|
| `state` | `waiting`, `installing`, `starting` (about to start the app), or `running` (known to be alive). A device that cannot tell stays in `starting` |
| `app` | The installed app with `name`, `version` and `sha256`, or `null` |
| `settings` | The stored values and the bootstrapper's defaults (section 9) |
| `errors` | `errors.app` gives the reason an installation failed (section 7) |

## 9. Settings

Settings are keys with string values. The profile decides how they are stored, handed to the app and changed by the app.

- A key is `[a-z0-9_]`, up to 64 characters. Apps with the same profile use the same key with the same meaning.
- The bootstrapper's keys start with `bs_`, or are the connection keys in [optional.md](optional.md). The app may read them but does not redefine them.
- All settings follow the same rules. Passwords and tokens in the settings table are sent as strings like any other value.
- The first `sync` on each connection replaces the manager's entire record of reported settings. Later calls update only the keys they contain.

### How the manager handles edits

The admin page and tools supply only the new values. The manager handles each key independently. It keeps the following information per key, all local to the manager.

| Item | Meaning |
|---|---|
| Current | The last value reported by the device |
| Sent | An edit sent to the device, awaiting its result |
| Pending | An edit still to be sent |

Each edit has a **base** and a **requested value**.

1. If an edit is already pending, replace only its requested value. Otherwise use the value just sent as the base while awaiting a result, or Current if no result is due.
2. On `sync`, record the device's values first. A result ends the corresponding Sent edit, even if the device returned a different value.
3. Before sending a pending edit, compare its base with Current. Compare strings exactly. A missing key matches only a missing key. If they differ, cancel that edit and keep Current. If they match, send the requested value and move the edit to Sent.
4. On disconnect, keep only the newest unresolved edit for each key as Pending, with its original base. Clear Sent. Wait for the next snapshot before applying rule 3.

If an edit ends or is cancelled and Current differs from the requested value, tell the administrator that the setting was not applied.

For example, the device last reported brightness 60. The administrator requests 80 and then 90.

| When 90 was requested | Base for 90 | What happens next |
|---|---|---|
| Before the manager sent 80 | 60 | The manager sends 90 if the device still reports 60 |
| After the manager sent 80 | 80 | If the device reports 80, the manager sends 90 |
| After the manager sent 80 | 80 | If the device reports 75, the manager keeps 75 and cancels 90 |

In another case, while offline the device changed brightness from 60 to 75 and left the title at Lamp. The manager had queued brightness 80 and title Desk. On reconnect only the title still matches its base.

```json
{"state": "waiting", "app": null, "settings": {"brightness": "75", "title": "Lamp"}}
{"settings": {"title": "Desk"}}
{"settings": {"title": "Desk"}}
{}
```

### What the device returns

The device stores the settings received in one response together. If any key cannot be stored, it stores none of them. In either case it returns **all requested keys with their actual values** in one call. It may also report unrelated local changes. If a requested key still has no value or default, the device returns `null` for that key to indicate absence.

Here the manager asks for two edits. The device cannot store the brightness and returns both existing values.

```json
{}
{"settings": {"brightness": "120", "title": "Desk"}}
{"settings": {"brightness": "60", "title": "Lamp"}}
{}
```

The returned values finish the request. The manager does not retry a difference on its own. For connection keys the device reports the values stored for trial and reports the restored values if the trial fails (see [optional.md](optional.md)).

## 10. `restart`

Every bootstrapper, and every app that connects by itself, handles `restart`. It answers and then boots the device again right away, in the way the profile decides.

- The manager records the last known `boot` when restart is requested and sends `restart` if the device is connected. If it has never seen one, it takes the first approved `hello` as the baseline and sends `restart`.
- The answer acknowledges receipt. Only an approved `hello` with a different `boot` completes the request. Compare before resending, even if the answer was lost.
- The same `boot` means a reconnect, including a handover from bootstrapper to app. The manager sends the pending request again. A new `boot` tells the manager that the device booted again, whatever the cause.

```mermaid
sequenceDiagram
    participant A as administrator or tool
    participant M as manager
    participant D as device
    A->>M: assign app 1.4.1
    M->>D: changed
    Note over D: 1.4.0 keeps running
    A->>M: restart
    M->>D: restart
    D-->>M: answer
    D->>M: hello (new boot)
    M-->>D: approved
    D->>M: sync (waiting, 1.4.0, all settings)
    M-->>D: install 1.4.1
    Note over D: clear installed app record
    D->>M: sync (installing, no app installed)
    M-->>D: empty result
    D->>M: GET /app/sha256
    M-->>D: app file
    D->>M: sync (1.4.1 installed, starting)
    M-->>D: empty result
    Note over D: app 1.4.1 runs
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


