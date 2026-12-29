# Features

These are chosen and added on top of [specification.md](specification.md). A device keeps to a section only if it announces that feature.

The names and meanings of features are defined per profile. The names below are defined in advance by the specification. The manager sends messages based on these names. A feature that needs larger messages than those in `specification.md` gives its own size.

| Name in `supports` | What it gives | Without it |
|---|---|---|
| `settings` | Change the app's settings remotely | Deploy a new app to change them |
| `connectionSettings` | Safely change the Wi-Fi or the manager's address remotely | Change them at the device itself |
| `hold` | Hold the app back and look into it | Replace a bad app with a fixed one |
| `debugLog` | See remotely the log that the app prints | Connect to the device directly |
| `crash` | Know where the app died | Know only that it died |

Additions that are not announced and only add fields to `report` are at the end.

## `settings`

The settings table is the minimal way for the manager and a device to exchange values, and works even on small devices.

### Layers

All values are strings, seen in four layers. All layers have the same form and are handled the same way. If an upper layer does not have a value, the one below is used.

| Layer | Contents | Written by |
|---|---|---|
| update | Values to be moved to base at the next boot | The app, and the bootstrapper on receiving `set` |
| base | The values that have been set | Only the bootstrapper |
| const | Defaults put in at build time. Read-only | The build |
| empty value | The value when no layer has one | |

```mermaid
flowchart TB
    manager["manager"] -->|"set"| update
    app["app"] -->|"changes a value"| update
    subgraph table["settings table on the device"]
        update["update"] -->|"moved on boot"| base["base"]
        const["bootstrapper's const"]
    end
    base --> merged["merged values"]
    const --> merged
    merged -->|"handed over"| app
    merged -->|"report"| manager
```

- On boot the bootstrapper moves update into base and clears update. It writes base first. If power is lost midway, the move is repeated with the same result.
- The bootstrapper and the app each have their own const. The bootstrapper does not know the app's const, so the values it reports do not include the app's defaults.
- When several keys are written at once, either all of them are written or none.
- An implementation may leave out a value equal to the one in the layer below.
- There is no operation for deleting a value. To return to a default, set the default as the value.

### Keys

- `[a-z0-9_]`, up to 64 characters.
- The meaning of a key is tied to the profile. Apps with the same profile use the same key with the same meaning. To change the meaning, use a new name. A value left behind after the app changes is therefore not garbage.
- The bootstrapper's keys are the connection keys (see `connectionSettings`) and keys starting with `bs_`. The app may read them but does not redefine them.

### Changes by the manager

```json
{"method": "set", "params": {"settings": {"brightness": "80", "title": ""}}}
```

- The device writes the values of the given keys to update, and answers with `{}` after they are stored. The new values are used from the next boot.
- If any value cannot be accepted, nothing is changed and the answer is error 3.
- A `set` is at most 8 KB.
- The manager delivers a change once and does not keep the values in sync afterwards. Doing so would undo values that the app changed.
- On a device whose app connects directly, an app that can handle `set` puts `settings` in the `supports` of its connection. If it does not, the manager sends `set` the next time the bootstrapper connects.

### Reporting to the manager

The bootstrapper puts `settings` in its first `report` after boot. It is the merged value of the bootstrapper's const and base. The app does not report it, because that would put more burden on the app. So a value that the app changed itself appears at the manager as the old value until the next boot. This is an accepted limitation.

- For a key ending in `password` or `token`, `true` is sent instead of the value. An empty value is sent as it is.
- A key that is in neither layer is left out.

### Handing over to the app

The bootstrapper hands the whole table to the app. It does not pick keys or hide secret values; the app decides what to use. The profile decides how it is handed over, the format in which the table is stored, and whether the `token` is kept in this table.

### The list of settings in the app package

An app that reads settings lists them under `settings` in `manifest.json`. This lets the admin page show the settings fields even before the app is installed. Keys that are not in the list can also be set, and the app receives the whole table.

```json
{"settings": [
  {"key": "brightness", "description": "Brightness, 0 to 100", "default": "80"},
  {"key": "album_url", "description": "Address to fetch photos from", "required": true}]}
```

| Field | Meaning |
|---|---|
| `key` | Required. The bootstrapper's keys are not listed |
| `description` | What it is and what values it takes |
| `default` | The value in the app's const. The build produces the app and this list from one source |
| `required` | `true` if the app cannot do its job when the value is empty |
| `live` | `true` if the app uses a new value right away, without booting again |

The manager only displays the list and does not check whether values are valid.

## `connectionSettings`

A device with this feature must also have `settings`. **New values are committed only after a connection has actually been made with them. If that fails, the values that worked before are used.**

| Connection key | Meaning |
|---|---|
| `wifi_ssid`, `wifi_password` | Only for devices that connect over Wi-Fi themselves |
| `manager_url` | The manager's address, without a trailing `/` |
| `token` | The secret given by that manager. Not used by profiles that do not keep it in the table |

- The connection keys are handled as one set. If update contains a connection key, the device first tries to connect with the new set on boot.
- If `manager_url` is changed without giving a `token`, the `token` of the new set is empty. The `token` of one manager is not sent to another.
- The set that connected is written to base in full, including values that came from const. The app uses only the connection values in base.
- A device without `connectionSettings` rejects a `set` containing a connection key with error 3.

| Result of connecting with the new set | What the device does |
|---|---|
| Approved | Writes it to base and commits it |
| Waiting for approval by the new manager | Uses the manager of the previous set. Keeps the new set and checks it first on every boot |
| Failed, and the previous set connects | Discards the new set and records `settingsRejected` |
| Both failed | Discards nothing and keeps trying both. The new access point may still be starting up |

## `hold`: holding back the app

- When the manager puts `"hold": true` in `desired`, the bootstrapper does not start the app and waits in the state `waiting`. A running app is not stopped.
- If the manager cannot be reached, the device cannot know about the hold, so it starts the app.
- The command `start` ignores the hold this one time and starts the app. If the app is already running, the device only answers.

## `debugLog`

The app prints as usual. The bootstrapper, or a library supplied by the profile, delivers the output.

```json
{"method": "watch", "params": {"seconds": 120}}
{"method": "debug", "params": {"from": 120, "lines": ["wifi: connected", "album: 404"]}}
```

- Both are notifications without an answer. When the manager sends `watch`, the device sends `debug` for `seconds` seconds. 0 stops it.
- The device keeps some recent lines and sends those first when it receives `watch`.
- Each line has a number that increases within a `boot`, and `from` is the number of the first line. The manager drops numbers it already has, and shows skipped numbers as lost lines.
- A line is at most 1 KB, and one `debug` at most 4 KB.
- A backlog does not hold up the app. When space runs out, the oldest lines are dropped first.

## `crash`

A device that can save its state when it dies uploads that state on the next boot.

```
POST <manager's address>/crash?app=<sha256>
Authorization: Bearer <token>
```

- The profile decides the format of the body, and the manager does not look inside. It is at most 1 MB.
- `app` is the `sha256` of the app that died. It is left out if the bootstrapper died.
- After receiving 200 the device deletes the data. A failure does not prevent the app from starting, and the upload is tried again on the next boot.
- The data is memory contents and may include secrets. The manager shows it only to the administrator and the cli.

## Additions to `report`: not announced

### `nextConnect`: closing the connection

A device that cannot stay connected may close the connection when it has said what it has to say. In that case it puts `nextConnect` in its `report`: the seconds until it connects again. A device that cannot answer pings while installing does the same before it installs.

### `log`: records

A `report` may also contain `log`. `uptime` is in seconds since boot.

```json
{"log": [{"uptime": 0.4, "event": "booted", "cause": "crash"},
         {"uptime": 3.1, "event": "text", "text": "connected to home"}]}
```

| `event` | Additional values |
|---|---|
| `booted` | `cause`: `powerOn`, `requested`, `crash`, `watchdog`, `brownout`, `sleep`, `update`, `unknown` |
| `settingsRejected` | `keys`: names of the discarded connection keys |
| `text` | `text`: any other text |

- The device keeps the records until the `report` is answered. The manager drops identical records from the same `boot`.
- While the start of the app is being delayed because it keeps dying, `report` contains `earlyDeaths` (the number of deaths in a row) and `nextStart` (seconds until the app is started).
