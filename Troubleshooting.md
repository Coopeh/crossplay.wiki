Open the Crossplay menu first. It shows the current song and what Crossplay is doing with it, including the reason when Spotify is playing instead of Music.app.

## Nothing plays in Music.app

- Check that "Mirror Spotify to Apple Music" is on.
- If the menu shows a blocked permission, use its button to open the right System Settings pane. Crossplay needs Apple Music access and Automation for both Spotify and Music.
- If the menu warns about Sync Library, turn it on in Music.app's Settings, General. The menu also says so when the account has no Apple Music subscription.
- If Spotify is playing to a Spotify Connect device, switch its output back to this Mac.

## The menu says "Unmatched, playing in Spotify"

Crossplay found no Apple Music recording with the same title and artist and a close enough length, so Spotify plays that song.

## The wrong version plays

A title search can confuse two versions with the same title and length. [[Spotify sign-in]] matches by recording code instead, for songs that are neither remembered nor already in your library.

## Songs overlap or change at the wrong moment

Turn off Crossfade songs, and Automix if your version shows it, in Spotify's Settings, Playback.

## Spotify is still muted

Open Crossplay or Spotify again. The saved volume is restored when either one starts. While Spotify plays to a Connect device, the restore waits until playback returns to the Mac.

## Spotify sign-in expired

Settings shows when the sign-in has expired. Choose "Sign in to Spotify" again. Crossplay keeps working in the meantime, using the title search.

## Diagnostics log

Choose "Reveal diagnostics log" in the menu. The log is `~/Library/Logs/Crossplay/crossplay.log`, and it moves to `crossplay.log.1` at 1 MB.

Attach it when you [report a bug](https://github.com/Coopeh/crossplay/issues). It lists the songs you played, so remove anything you would rather not post publicly.
