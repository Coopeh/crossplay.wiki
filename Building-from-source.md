## Build and run

You need Xcode with the macOS 26 SDK.

```sh
git clone https://github.com/Coopeh/crossplay.git
cd crossplay
brew install xcodegen
xcodegen generate
open Crossplay.xcodeproj
```

Run the Crossplay scheme in Xcode. The project signs with a team, so set your own `DEVELOPMENT_TEAM` in `project.yml` first and run `xcodegen generate` again. The "Forks" section of [[Signing and releasing]] lists the bundle identifier and MusicKit changes you need as well.

## Tests

The logic that does not need the app bundle is in the `CrossplayCore` Swift package:

```sh
cd CrossplayCore && swift test
```

## Where things are

`CrossplayCore` holds the mirror's state machine, the matching rules and the Spotify Web API client. The `Crossplay` app target holds the UI and the adapters that talk to Spotify and Music.app. The [[Design]] page describes each component.

## App icon

The icon is an Icon Composer file, `Crossplay/AppIcon.icon`: a blue gradient fill with the cyan and white strands as separate layers, which macOS 26 renders with Liquid Glass and its dark, clear and tinted variants. Open it in Icon Composer (Xcode, Open Developer Tool) to change it.
