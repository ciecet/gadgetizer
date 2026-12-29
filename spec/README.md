# Gadgetizer specification

Gadgetizer(g8r) remotely manages the apps that run on a set of managed devices. Each device has a bootstrapper, which is paired with a manager. The manager assigns an app to the device, and the bootstrapper installs and starts it. The manager stores settings and collects status and logs.

```mermaid
flowchart TB
    person["administrator"] -->|"admin page"| manager
    tools["cli, AI agents,<br/>other tools"] -->|"API"| manager
    manager["manager"]
    subgraph d1["device"]
        b1["bootstrapper"] -->|"installs and starts"| a1["app"]
    end
    subgraph d2["device"]
        b2["bootstrapper"] -->|"installs and starts"| a2["app"]
    end
    manager <-->|"assigned app, settings,<br/>status, logs"| b1
    manager <--> b2
    a1 <-->|"the app's own data"| service["any other service"]
```

## Files

**[specification.md](specification.md) is the core.** It alone is enough to make a bootstrapper or the core of a manager. Each of the other files is only for those who use what it describes.

| File | Contents | For |
|---|---|---|
| [specification.md](specification.md) | What every device, app and manager keeps to, without exception | Everyone |
| [features.md](features.md) | What only some devices can do | Devices that have the feature |
| [profiles.md](profiles.md) | What to decide, recommendations and default values | Whoever makes a profile |
| [manager-api.md](manager-api.md) | The API used by tools such as the cli | Whoever makes a tool or the manager |
| [manager-hosting.md](manager-hosting.md) | How to attach the manager to a host | Whoever sets up a host or makes the manager |
| [test-cases.md](test-cases.md) | Situations to test and their results | Whoever tests a device or the manager |

The contents of a particular profile and the way it is built are not described here.

## Direction of the design

These explain the choices made in the files above. They are aims, not rules.

- One specification should work for many kinds of devices. So what everyone keeps to is small, simple and clear, and what does not suit every device is optional.
- Rather than adding a rule for each problem, look for a simple criterion that solves several cases together, and change the foundation if needed.
- Commands should be answered as quickly as possible, without waiting for the device to ask once in a while.
- The bootstrapper and the app should help each other, not guard against each other.
- Another person's device should be paired with that person's manager. There is no registration key; one can be added later if needed.
- An app should need to know as little as possible about Gadgetizer, including how its logs are delivered. Its own data does not have to go through the manager.
- The bootstrapper should take little space, so that the app is free to use the rest.
- The bootstrapper should not die easily, and if it dies it should do its best to come back.
- People who make apps, and AI agents, should be able to see status and logs through the manager and take the next step.
