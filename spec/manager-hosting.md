# Attaching the manager to a host

The manager and the host in front of it are separate programs, and neither contains the other's code.

```mermaid
flowchart LR
    person["person's browser"] --> login
    clients["devices, tools"] --> pass
    subgraph host["host"]
        login["login check"]
        pass["passes through"]
    end
    login -->|"/admin, with the<br/>person's name and the secret"| admin
    pass -->|"all other paths"| token
    clients -.->|"may also connect directly"| token
    subgraph manager["manager"]
        admin["admin page"]
        token["check of each token"]
    end
```

## 1. Settings given at start

| Setting | Example | When |
|---|---|---|
| Address and port to listen on | `127.0.0.1:19200` | Always |
| Address seen from outside | `https://example.com/g8r` | Always |
| Login method | `password` or `proxy` | Always |
| Logout address | `https://example.com/logout` | With `proxy`. Optional |
| Secret known only to the host and the manager | A long random value | With `proxy` |
| Name of the header that carries the person's name | `Remote-User` (default) | With `proxy` |

## 2. Addresses

- The manager uses only the "address seen from outside", also for the address it tells devices.
- The admin page uses only relative addresses.
- The host forwards the path unchanged, including the leading part (`/g8r` in the example above).

## 3. Login

| Path | Checked by |
|---|---|
| `/admin` | The host. It lets in only the people who are allowed, and adds the name in a header |
| Everything else (devices, tools) | The manager, by `token`. The host lets these through |

**With `proxy`**

- The host provides the login page.
- The host removes any name header and secret header that come from outside, and adds its own.
- The manager rejects a request to `/admin` that lacks the name or the correct secret.
- A device may connect directly, without going through the host.
- The admin page shows a logout button if there is a logout address.

**With `password`** the manager handles login and logout itself, without a host.

When the admin page gets a redirect or a 401, the login has expired and it reloads. It does not reload when the manager is down.

The manager accepts a request under `/admin` that changes something only if the host in `Origin` equals `Host`.

## 4. What the host must do

- Let WebSockets through, and not close a quiet connection within 90 seconds.
- Accept requests large enough for an app package, which can be several megabytes.
- Forward only what comes from a trusted network. Anyone who can reach the manager can enter the approval queue.
- Forward the `Host` and `Origin` headers unchanged.
