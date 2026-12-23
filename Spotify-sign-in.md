Signing in to Spotify is optional. It makes queued songs start at once, and it picks the exact recording by its ISRC (the recording's unique code) when a song is neither remembered nor already in your library. Without it, Crossplay finds those songs by a title search.

You need Spotify Premium. Each person creates their own Spotify app, because Spotify limits a Personal-tier app to 5 users.

## Set it up

1. Open Settings from the menu bar icon (Cmd-comma), open "How to set up" and choose "Open Spotify Developer Dashboard".
2. Create an app. Add the redirect URI `crossplay://callback` (the guide has a Copy button) and tick Web API.
3. Save, copy the Client ID into the Client ID field in Settings, and choose "Sign in to Spotify".

## What Crossplay can see

Crossplay asks for the `user-read-playback-state` scope only, which lets it read your playback queue. The tokens are kept in the macOS Keychain, and there is no client secret.

## What changes once you are signed in

Crossplay matches the next 3 songs in your queue ahead of time and starts them in Music.app with no gap. Songs not yet in your library are added only after the current song has played 10 seconds, so songs you skip without hearing can still end up in your library and in the "Spotify Mirror" playlist.
