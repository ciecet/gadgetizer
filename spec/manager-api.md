# The manager's API for tools

The exchange with devices is in [specification.md](specification.md). This file is for tools such as the cli. The look of the admin page is not specified.

Every tool talks to the manager only through this API. It lets people who make apps, and AI agents, upload an app, see the result and take the next step.

- The administrator approves, rejects and revokes tools on the admin page. A cli is approved for each PC.
- Approving devices and changing settings are done only by the administrator on the admin page, not through this API.
- Every approved tool, whether the cli or something like Home Assistant, can handle every device of the manager.
- The `token` of a tool and the `token` of a device cannot be used in place of each other.
- The address is the manager's address followed by `/api`. Bodies are JSON, and requests carry `Authorization: Bearer <token>`.
- A failure is answered with `{"error": "reason"}`: 400 bad request, 401 unknown `token`, 403 not approved yet, 404 not found, 413 too large.

## Requests

| Request | What it does |
|---|---|
| `POST /api/login`, `{"name": "my-pc"}` | Called without a `token`. The answer is `{"code", "token"}`. The `token` can be used once the administrator approves it |
| `GET /api/login` | `{"approved": false, "name": "my-pc"}`. The tool asks until it is approved |
| `GET /api/apps` | List of the uploaded apps |
| `POST /api/apps`, the body is an app package | Uploads an app. If it already exists, the existing one is returned. This is not an error |
| `GET /api/devices` | List of the devices, each in the form shown below |
| `GET /api/devices/<id>` | The state of one device |
| `POST /api/devices/<id>/deploy`, `{"sha256": "..."}` | Assigns the app and, if needed to run it right away, also sends `restart`. If the app cannot be used on the device, the answer is 400 with the reason |
| `POST /api/devices/<id>/restart` | Sends `restart` |
| `GET /api/devices/<id>/log?after=<next>` | Records and debug log |
| `GET /api/devices/<id>/crashes`, `.../crashes/<sha256>` | List and contents of the crash data |

## State of a device

```json
{"id": "a0b1c2d3e4f5", "name": "desk", "profile": "lamp-ffbbf8f3f10d",
 "bootstrapper": "1.0.0", "supports": ["settings"],
 "connected": true, "from": "bootstrapper", "heardAt": 1798316591,
 "app": {"name": "reading-light", "version": "1.4.1", "sha256": "60303ae2..."},
 "reported": {"state": "running", "app": {"name": "reading-light", "version": "1.4.1", "sha256": "60303ae2..."}},
 "deployment": {"sha256": "60303ae2...", "state": "running", "by": "my-pc"}}
```

- `app` is the assigned app, and `reported` is what the device last reported. Times are in seconds since 1970.
- `from` tells whether the bootstrapper or the app is connected.
- The values of settings are not included.

`deployment` is the result of the last deployment. The manager judges it, so that tools do not each judge it differently.

| `state` | Meaning | Final |
|---|---|---|
| `waiting` | The device has not begun yet | |
| `installing` | Installing | |
| `starting` | The app was started, and the manager is watching whether it dies right away | |
| `running` | Success | ✓ |
| `failed` | Failure. `reason` is `failed.reason` from the `report`, or `died` if the app died after starting | ✓ |
| `replaced` | Another app was assigned before it finished | ✓ |

```mermaid
stateDiagram-v2
    [*] --> waiting: deploy
    waiting --> installing
    waiting --> starting: already installed
    waiting --> failed: cannot be installed
    installing --> starting
    starting --> running: stays alive
    starting --> failed: dies
    running --> [*]
    failed --> [*]
```

If another app is assigned before `running` or `failed`, the state becomes `replaced`.

- An app that reported `running` counts as a success if it is still alive 20 seconds later. A device that stays in `starting` counts as a success if it does not boot again for 60 seconds.
- For a failure that may succeed on another try, such as a download, the state stays `installing` with a `reason`. `profile` and `size` become `failed` right away.

## Log

The answer is `{"entries": [...], "next": "..."}`. Passing `next` as `after` in the next request continues from there. The manager returns the log it has already received even while the device is disconnected. The manager decides how long to keep it.

## cli

- It logs in, lists devices and their state, deploys, shows logs and fetches crash data, all through the API above.
- A deployment waits until it is finished, and on failure shows the reason and the log.
- It can output JSON, which is easy for AI agents to read.
