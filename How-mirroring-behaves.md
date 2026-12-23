With the mirror on, playing a song in Spotify plays the same recording in Music.app and mutes Spotify, which stays the remote and queue.

## Starting a song

Spotify pauses while Music.app starts the song, then plays on muted. Songs in your library, and songs matched before, start within about a second.

A song that is not in your library is added to it and to a "Spotify Mirror" playlist first, which can take several seconds of silence. After 10 seconds Spotify plays it instead.

At the end of a song, Music.app plays it out before the next one starts.

## Controls

| You do this | Crossplay does this |
|---|---|
| Pause, resume, skip forward, seek or repeat one song in Spotify, including from a phone acting as remote | Music.app follows |
| Pause or skip forward in Music.app, with media keys, AirPods or Control Center | Sends it back to Spotify |
| Play Spotify on a Spotify Connect device | Leaves Spotify audible and Music.app silent |
| Turn the mirror off, or quit Crossplay | Restores Spotify's volume and pauses Music.app |

If Music.app drifts more than 3 seconds from Spotify, Crossplay moves it back into step. When a song has no match, Spotify stays audible. If Music.app stops partway through a song, Spotify plays the rest of it.

If Crossplay crashes while Spotify is muted, the volume comes back the next time Crossplay or Spotify starts.

## Limits

- Crossplay mirrors only while Spotify plays on this Mac.
- Gapless albums get a short gap at each track change.
- Spotify keeps streaming its own audio while muted.
- A song new to your library takes a few seconds before Music.app can play it, so its start waits in silence.
- Skip back in Music.app restarts the current song when it is more than a few seconds in, and Crossplay does not forward that to Spotify.
- Without [[Spotify sign-in]], a title search can pick a different version of a song when titles and lengths coincide.
- Songs you skip after they have been added stay in your library and the "Spotify Mirror" playlist. Crossplay never removes anything.

The [[Design]] page has the exact timings and the reasons for them.
