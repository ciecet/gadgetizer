# Manager API

- The administrator approves, rejects and revokes tools on the admin page. A cli is approved for each PC.
- Every approved tool acts with the authority of the administrator on every device. The current API has no endpoints for approving devices or tools.
- The `token` of a tool and the `token` of a device cannot be used in place of each other.
- The address is the manager's address followed by `/api`. Bodies are JSON, and requests carry `Authorization: Bearer <token>`.
- A failure is answered with `{"error": "reason"}`: 400 bad request, 401 unknown `token`, 403 not approved yet, 404 not found, 413 too large.

## Requests

| Request | What it does |
|---|---|
| `POST /api/login`, `{"name": "my-pc"}` | Called without a `token`. The answer is `{"code", "token"}`. The `token` can be used once the administrator approves it |
| `GET /api/login` | `{"approved": false, "name": "my-pc"}`. The tool asks until it is approved |
| `GET /api/apps` | List of the uploaded apps |
| `POST /api/apps`, the body is an app package | Uploads an app. If it already exists, the existing one is returned |
| `GET /api/devices` | List of the devices, each in the form shown below |
| `GET /api/devices/<id>` | The state of one device |
| `GET /api/devices/<id>/settings` | The last settings reported by the device |
| `POST /api/devices/<id>/settings` | Requests changes to the supplied keys. Returns 202 with `{}` when accepted |
| `POST /api/devices/<id>/deploy`, `{"sha256": "..."}` | Assigns the app and, if needed to run it right away, also sends `restart`. If the app cannot be used on the device, the answer is 400 with the reason |
| `POST /api/devices/<id>/restart` | Sends `restart` |
| `GET /api/devices/<id>/log?after=<next>` | Records and debug log |
| `GET /api/devices/<id>/crashes`, `.../crashes/<sha256>` | List and contents of the crash data |

## State of a device

```json
{"id": "a0b1c2d3e4f5", "name": "desk", "profile": "lamp-ffbbf8f3f10d",
 "bootstrapper": "1.0.0", "supports": ["dimmer"],
 "connected": true, "from": "bootstrapper", "heardAt": 1798316591,
 "app": {"name": "reading-light", "version": "1.4.1", "sha256": "60303ae2..."},
 "reported": {"state": "running", "app": {"name": "reading-light", "version": "1.4.1", "sha256": "60303ae2..."}},
 "deployment": {"sha256": "60303ae2...", "state": "running", "by": "my-pc"}}
```

- `app` is the assigned app, and `reported` is the latest state reported by the device through `sync`. Times are in seconds since 1970.
- `from` tells whether the bootstrapper or the app is connected.
- `reported` excludes `settings` and `errors`.

`deployment` is the result of the last deployment, as judged by the manager.

| `state` | Meaning | Final |
|---|---|---|
| `waiting` | The device has not begun yet | |
| `installing` | Installing | |
| `starting` | The device sent `starting` and the manager is watching for an early exit | |
| `unknown` | The connection was lost during observation of the new app | |
| `running` | Success | ✓ |
| `failed` | Failure. `reason` is `errors.app` from `sync`, or `died` if the app died after starting | ✓ |
| `replaced` | Another app was assigned before it finished | ✓ |

```mermaid
stateDiagram-v2
    [*] --> pending: deploy
    state pending {
        [*] --> waiting
        waiting --> installing
        waiting --> starting: already installed
        installing --> starting
    }
    pending --> unknown: disconnected during observation
    unknown --> pending: fresh state
    pending --> running: observed success
    pending --> failed: observed failure
    pending --> replaced: assignment changed
    unknown --> replaced: assignment changed
    running --> [*]
    failed --> [*]
    replaced --> [*]
```

- Judge the deployed hash only. During installation, `app: null` means no app is available to start. A result with `errors.app` makes the deployment of the requested hash `failed`. The device waits and retries without launching the previous app.
- Count success after 20 seconds of continuous observation from `running`, or 60 seconds from `starting` if the device cannot report `running`. Start the latter timer only once the pre-launch exchange ends with no changes outstanding.
- A disconnect during the observation period leaves the outcome `unknown`. Elapsed time offline and a new `boot` alone prove neither success nor failure. On reconnect, use fresh `sync` evidence and begin any observation period again. A final result stands across disconnects.

## Settings

The cli and the admin page can read and edit every key, including Wi-Fi credentials and any token in the settings table. The device list and device details omit settings. Use the settings endpoint to read them.

For example, a `GET` may return the following object.

```json
{"wifi_ssid": "home", "wifi_password": "example-password", "brightness": "60"}
```

A `POST` takes only the new values.

```json
{"wifi_ssid": "workshop", "wifi_password": "another-example"}
```

The manager chooses the base for each edit as described in [section 9](specification.md#9-settings). A 202 response means the manager has queued the edits. A `GET` continues to show the last reported values until the device reports a change.

## Log

The answer is `{"entries": [...], "next": "..."}`. Passing `next` as `after` in the next request continues from there. The manager also returns what it received before the device was disconnected, and decides how long to keep it.

## cli

- It logs in, lists devices and their state, reads and edits settings, deploys, shows logs and fetches crash data.
- The cli waits for a final result or `unknown`. On failure it shows the reason and the log. For `unknown` it says the outcome could not be determined.
- It can output JSON.
