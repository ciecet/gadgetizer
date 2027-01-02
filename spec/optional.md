# Optional functions

A device may do any of these, and does not announce them.

## Changing the connection

For update and base, see [profiles.md](profiles.md). New values are committed only after a connection has been made with them.

| Connection key | Meaning |
|---|---|
| `wifi_ssid`, `wifi_password` | Only for devices that connect over Wi-Fi themselves |
| `manager_url` | The manager's address, without a trailing `/` |
| `token` | The secret given by that manager, if the profile keeps it in the table |

- The connection keys are handled as one set. They stay in update until the next boot, when the device first tries to connect with the new set.
- If `manager_url` is changed without a `token`, the new `token` is empty.
- The set that connected is written to base in full, including values from const. The app uses only the connection values in base.
- A device that does not do this cannot store a connection key.

| Result of connecting with the new set | What the device does |
|---|---|
| Approved | Writes it to base |
| Waiting for approval by the new manager | Uses the previous set. Keeps the new set and checks it first on every boot |
| Failed, and the previous set connects | Discards the new set and records `settingsRejected` |
| Both failed | Keeps trying both |

## Debug log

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

## Crash data

A device uploads the state it saved when it died, on the next boot.

```
POST <manager's address>/crash?app=<sha256>
Authorization: Bearer <token>
```

- The profile decides the format of the body. It is at most 1 MB.
- `app` is left out if the bootstrapper died.
- After receiving 200 the device deletes the data. If the upload fails, the app is started anyway, and the upload is tried again on the next boot.
- The data may include secrets. The manager shows it only to the administrator and the cli.

## Additions to `sync` requests

### `nextConnect`

A device that cannot stay connected, or cannot answer pings while installing, puts `nextConnect`, the seconds until it connects again, in its `sync` request and closes the connection after the answer.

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

The device keeps the records until the call carrying them gets a successful response. The manager drops identical records from the same `boot`.

### `earlyDeaths` and `nextStart`

The number of deaths in a row, and the seconds until the app is started, while the start is delayed because the app keeps dying.
