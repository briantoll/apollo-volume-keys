# Agent guide

A macOS menu-bar app that makes the volume and mute keys drive a Universal
Audio Apollo's MONITOR level. [README.md](README.md) covers what it does, the
protocol, and how users install it; read it first. This file covers what you
need to change the code safely.

## Safety: this controls real hardware on the developer's Mac

The app is usually installed and running on the machine you are working on,
attached to real studio monitors. Ask before doing any of these:

- **`./build.sh install`** kills the running app, replaces the copy in
  `~/Applications`, and re-signs it. The new ad-hoc signature invalidates the
  Accessibility grant, which the user must then remove and re-add by hand.
- **`quit`** on any build of the binary terminates the installed app, which
  it finds by bundle ID.
- **`start` and `login on|off`** act on the bundle the binary sits in. Run
  from `./build`, `start` launches a second copy with its own Accessibility
  prompt, and `login on` registers the build copy as the login item.
- **Sending `set` commands to `127.0.0.1:4710`.** That moves the real monitor
  level, and there is no volume ceiling. `get` and `subscribe` are read-only.
- **`swift make-icon.swift`**, with or without an argument, overwrites the
  tracked `AppIcon.icns`. Run it only when changing the icon design.

Safe at any time: `./build.sh` (builds into the ignored `./build` only), and
the `help` and `status` commands.

## Build and verify

```sh
./build.sh
"build/Apollo Volume Keys.app/Contents/MacOS/ApolloVolumeKeys" status
```

There are no tests, linter, or CI. A clean compile plus `status` is the whole
automated check. `status` opens its own engine connection and reports
`UA Mixer Engine not reachable`, `not connected`, `connected, -32 dB`, or
`connected, muted`.

Key handling, the menu-bar item, and Accessibility cannot be checked from a
shell: they need the installed app, the Apollo, and a person pressing keys.
Say so plainly when a change touches them rather than claiming it is verified.

Requires Xcode Command Line Tools. The code is built with `-swift-version 5`.

Known gap: `Info.plist` declares macOS 13 as the minimum, but `build.sh`
passes no `-target`, so the binary is stamped with the build host's OS version
(`vtool -show-build` shows `minos`). A build made on a newer macOS will not
launch on an older one, whatever the plist says.

## Layout

| File | Role |
|---|---|
| `main.swift` | The whole program: engine client, output check, app, CLI |
| `build.sh` | Compiles, assembles the `.app`, ad-hoc signs; `install` deploys |
| `Info.plist` | Bundle metadata; `LSUIElement` keeps it out of the Dock |
| `make-icon.swift` | Draws and writes `AppIcon.icns` (checked in) |

`main.swift` in order, by its `// MARK:` sections:

- **`Engine`**: one TCP connection to the UA Mixer Engine. Discovers the
  monitor output, subscribes to level, mute, and `DeviceOnline`, reconnects
  every 3 s on failure. `isLive` is the single "can we control it" test.
- **`defaultOutputIsApollo()`**: Core Audio check that the default output's
  manufacturer or name contains "Universal Audio".
- **`App`**: status item, the media-key event tap, and the Accessibility wait.
- **Command line**: `runCLI` and the top-level code that picks CLI or app.

## Things that are not obvious from a quick read

- **One file, top-level code.** `build.sh` compiles `main.swift` alone, and
  top-level statements are only allowed in `main.swift`. A second source file
  means adding it to the `swiftc` line.
- **The binary is both the app and the CLI.** Any argument makes it a command
  that exits; no arguments starts the app. The installed `apollo-volume-keys`
  is a shell wrapper, not a symlink, so `Bundle.main` still resolves.
- **Everything runs on the main queue**: the connection, timers, the Core
  Audio listener, and the event tap. There is no locking; keep it that way or
  add it deliberately.
- **The event tap callback must stay fast.** It reads only cached state
  (`apolloIsOutput`, `engine.isLive`). Blocking in it makes macOS disable the
  tap.
- **`DeviceOnline` matters.** The engine keeps reporting the last level for an
  unplugged Apollo, so a known level does not mean a connected device.
- **Discovery takes the first device and the first `Monitor` output.**
  Multi-device setups are unhandled.
- **`step()` updates `db` optimistically** so held-key repeats compound
  without waiting for the engine's echo.
- **The protocol is undocumented.** The only references are the README's
  "How it works" section and the project linked under Credits. Tested on one
  model (Apollo Twin X Gen 2); do not assume paths exist on others.
- **The bundle ID `local.apollo-volume-keys`** is in `Info.plist` and as a
  fallback in `main.swift`. Change both together.

## Conventions

- No dependencies beyond system frameworks, and no Xcode project. Keep it
  that way unless asked.
- Comments explain why, not what. Match the existing terse style.
- User-visible behaviour is documented in `README.md`; update it in the same
  change (key behaviour, CLI commands, install steps, privacy claims). The
  Privacy section makes specific promises (media-key events only, localhost
  only, no files written), so a change that breaks one must be called out.
- The "Resource use" numbers in the README were measured by hand; do not
  edit them without re-measuring.
- Commit messages: a short imperative subject, then a body explaining the
  reason when it is not obvious. The remote is `origin` on GitHub; do not
  push unless asked.
