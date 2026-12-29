# Features

Each profile defines its features. The names below have the meaning given here in every profile. A device keeps to a section only if it announces that feature.

| Name in `supports` | What it gives |
|---|---|
| `settings` | Change the app's settings remotely |
| `connectionSettings` | Safely change the Wi-Fi or the manager's address remotely |
| `hold` | Hold the app back |
| `debugLog` | See remotely the log that the app prints |
| `crash` | Know where the app died |

## `settings`

### Layers

All values are strings. If an upper layer does not have a value, the one below is used.

| Layer | Contents | Written by |
|---|---|---|
| update | Values to be moved to base at the next boot | The app, and the bootstrapper on receiving `set` |
| base | The values that have been set | Only the bootstrapper |
| const | Defaults put in at build time | The build |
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

- On boot the bootstrapper writes update into base, and then clears update.
- The bootstrapper and the app each have their own const.
- When several keys are written at once, either all of them are written or none.
- A value equal to the one in the layer below may be left out.
- A value cannot be deleted.

### Keys

- `[a-z0-9_]`, up to 64 characters.
- Apps with the same profile use the same key with the same meaning.
- The bootstrapper's keys are the connection keys (see `connectionSettings`) and keys starting with `bs_`. The app may read them but does not redefine them.

### `set`

```json
{"method": "set", "params": {"settings": {"brightness": "80", "title": ""}}}
```

- The device writes the values to update, and then answers with `{}`. They are used from the next boot.
- If any value cannot be accepted, nothing is changed and the answer is error 3.
- A `set` is at most 8 KB.
- The manager delivers a change once and does not keep the values in sync afterwards.
- An app that connects by itself and handles `set` announces `settings`. Otherwise the manager sends `set` the next time the bootstrapper connects.

### `settings` in `report`

The bootstrapper puts `settings`, the merged value of its const and base, in its first `report` after boot. The app does not report it, so a value that the app changed appears at the manager after the next boot.

- For a key ending in `password` or `token`, `true` is sent instead of the value. An empty value is sent as it is.
- A key that is in neither layer is left out.

### Handing over to the app

The bootstrapper hands the whole table to the app. The profile decides how, the format in which the table is stored, and whether the `token` is kept in it.

### `settings` in `manifest.json`

```json
{"settings": [
  {"key": "brightness", "description": "Brightness, 0 to 100", "default": "80"},
  {"key": "album_url", "description": "Address to fetch photos from", "required": true}]}
```

| Field | Meaning |
|---|---|
| `key` | Required. The bootstrapper's keys are not listed |
| `description` | What it is and what values it takes |
| `default` | The value in the app's const |
| `required` | `true` if the app cannot do its job when the value is empty |
| `live` | `true` if the app uses a new value without booting again |

The manager only displays the list. Keys that are not in it can also be set.

## `connectionSettings`

This feature needs `settings`. New values are committed only after a connection has been made with them.

| Connection key | Meaning |
|---|---|
| `wifi_ssid`, `wifi_password` | Only for devices that connect over Wi-Fi themselves |
| `manager_url` | The manager's address, without a trailing `/` |
| `token` | The secret given by that manager, if the profile keeps it in the table |

- The connection keys are handled as one set. If update contains one, the device first tries to connect with the new set on boot.
- If `manager_url` is changed without a `token`, the new `token` is empty.
- The set that connected is written to base in full, including values from const. The app uses only the connection values in base.
- A device without `connectionSettings` rejects a `set` containing a connection key with error 3.

| Result of connecting with the new set | What the device does |
|---|---|
| Approved | Writes it to base |
| Waiting for approval by the new manager | Uses the previous set. Keeps the new set and checks it first on every boot |
| Failed, and the previous set connects | Discards the new set and records `settingsRejected` |
| Both failed | Keeps trying both |

## `hold`

- When the manager puts `"hold": true` in `desired`, the bootstrapper does not start the app and stays in `waiting`. A running app is not stopped.
- If the manager cannot be reached, the device starts the app.
- The command `start` starts the app this one time. If the app is already running, the device only answers.

## `debugLog`

The bootstrapper, or a library supplied by the profile, delivers what the app prints.

```json
{"method": "watch", "params": {"seconds": 120}}
{"method": "debug", "params": {"from": 120, "lines": ["wifi: connected", "album: 404"]}}
```

- Both are notifications. After `watch` from the manager, the device sends `debug` for `seconds` seconds. 0 stops it.
- The device keeps some recent lines and sends those first.
- Lines are numbered within a `boot`, and `from` is the number of the first line. The manager drops numbers it already has, and shows skipped numbers as lost lines.
- A line is at most 1 KB, and one `debug` at most 4 KB.
- Sending does not hold up the app. When space runs out, the oldest lines are dropped.

## `crash`

A device uploads the state it saved when it died, on the next boot.

```
POST <manager's address>/crash?app=<sha256>
Authorization: Bearer <token>
```

- The profile decides the format of the body. It is at most 1 MB.
- `app` is left out if the bootstrapper died.
- After receiving 200 the device deletes the data. If the upload fails, the app is started anyway, and the upload is tried again on the next boot.
- The data may include secrets. The manager shows it only to the administrator and the cli.

## Additions to `report`

These are not announced.

### `nextConnect`

A device that cannot stay connected, or cannot answer pings while installing, puts `nextConnect`, the seconds until it connects again, in its `report` and closes the connection.

### `log`

```json
{"log": [{"uptime": 0.4, "event": "booted", "cause": "crash"},
         {"uptime": 3.1, "event": "text", "text": "connected to home"}]}
```

`uptime` is in seconds since boot.

| `event` | Additional values |
|---|---|
| `booted` | `cause`: `powerOn`, `requested`, `crash`, `watchdog`, `brownout`, `sleep`, `update`, `unknown` |
| `settingsRejected` | `keys`: names of the discarded connection keys |
| `text` | `text`: any other text |

The device keeps the records until the `report` is answered. The manager drops identical records from the same `boot`.

### `earlyDeaths` and `nextStart`

The number of deaths in a row, and the seconds until the app is started, while the start is delayed because the app keeps dying.
