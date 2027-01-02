# Gadgetizer specification

Gadgetizer (g8r) manages devices that run apps. Each device has a bootstrapper, which is paired with a manager. The manager assigns an app to the device, and the bootstrapper installs and starts it. The device owns its state. The manager keeps the last reported values, requests changes to settings and collects logs.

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
    manager <--> b1
    manager <--> b2
```

## Files

**[specification.md](specification.md) is the core.** It alone is enough to make a bootstrapper or the core of a manager. Each of the other files is supplimentary for those who use what it describes.

| File | Contents |
|---|---|---|
| [specification.md](specification.md) | What every device, app and manager keeps to, without exception |
| [profiles.md](profiles.md) | What to decide, recommendations and default values |
| [optional.md](optional.md) | What a device may do |
| [manager-api.md](manager-api.md) | The API used by tools such as the cli |
| [manager-hosting.md](manager-hosting.md) | How to attach the manager to a host |
