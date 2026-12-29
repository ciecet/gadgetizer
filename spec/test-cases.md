# Situations to test

These are the results of following [specification.md](specification.md). They add no rules.

| Situation | Result |
|---|---|
| First power-on, before approval | The device waits while connected, and continues as soon as it is approved |
| Approved, but no app assigned | The device starts the installed app if there is one. Otherwise it waits while connected |
| The manager is off | The device starts the installed app if there is one. Otherwise it keeps trying to connect |
| Power is lost during installation | The incompletely installed app is not started |
| An app with a different profile is assigned | The device does not install it and reports `failed` |
| An app that dies right after starting is replaced with a fixed one | The fixed app is installed |
| The answer to `restart` is lost and the device boots again | The device boots again only once |
| The connection is lost before `restart` arrives | The device receives it after reconnecting |
| `restart` is sent while an app is running | The device boots again |
| The network is lost silently | Both sides notice and the device reconnects |
| The device is deleted at the manager | The app keeps running. The bootstrapper registers again the next time it connects |
| The device announces a new profile with the same `token` | The approval is kept. The previously assigned app is not installed |
| A device without `supports` | Everything in `specification.md` works |
