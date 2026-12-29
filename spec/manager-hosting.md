# Attaching the manager to a host

The manager is an independent program. It meets the host in front of it only through what is written here, and neither contains the other's code. "Host" covers both the proxy that forwards requests and the server that checks logins, which may not be a single program.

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

- The manager does not guess its own address and uses only the "address seen from outside". The address it tells devices comes from this.
- The admin page uses only relative addresses.
- The host forwards the path unchanged, including the leading part (`/g8r` in the example above). The manager knows that part from the "address seen from outside".

## 3. Login

| Path | Checked by |
|---|---|
| The admin page, under `/admin` | The host. It adds the name in a header and forwards the request only for people who are allowed in |
| Everything else (devices, tools) | The manager, by each one's `token`. The host lets these through without requiring a login |

**With `proxy`**

- The host provides the login page and handles the login. The manager provides the admin page.
- The host must remove any name header and secret header that come from outside, and add its own.
- The manager rejects a request to `/admin` that lacks the name or the correct secret.
- This check is not made on the other paths, so a device may connect directly without going through the host.
- The manager's page has the logout button, which leads to the address given in the settings. Without an address the button is not shown.

**With `password`** the manager handles login and logout itself, without a host.

**If the login expires midway** the admin page takes a redirect or a 401 to mean that the login has expired, and reloads. The host then sends the person to the login page. The page does not reload when the manager is down.

**Requests forged by another site (CSRF)** are blocked by the manager itself. A request under `/admin` that changes something is accepted only if the host in `Origin` equals `Host`.

## 4. What the host must do

- Let WebSockets through, and not close a quiet connection within 90 seconds.
- Accept requests large enough for uploading an app package. A package can be several megabytes, and nginx stops at 1 MB unless configured otherwise.
- Forward only what comes from a trusted network. Device registration and tool login are accepted without a `token`, so if the manager is open to the internet, anyone can enter the approval queue.
- Forward the `Host` and `Origin` headers unchanged.
