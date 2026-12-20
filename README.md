# Go-shortcut-launcher

A one-file redirect page that opens an iOS Shortcut, or a song, movie or series in its app, from an https link.

Why: pages inside the Claude app cannot open app links such as `shortcuts://`, but they can open
https links. This page receives the Shortcut name in the link's hash and hands
`shortcuts://run-shortcut?name=<name>` to iOS.

    https://idorabin.github.io/go-shortcut-launcher/#run=Open%20Kan   runs the Shortcut "Open Kan"
    https://idorabin.github.io/go-shortcut-launcher/#open=spotify-track&id=<22-char id>   opens a Spotify track
    https://idorabin.github.io/go-shortcut-launcher/#log              this device's open log, with Copy

- Accepts only a Shortcut name (letters, digits, space, `. _ -`, up to 80), or a known kind plus an ID that matches that kind's pattern (Spotify, YouTube, Netflix, Apple TV, IMDb; table in the code). Never a URL, so it is not an open redirect.
- More than 5 opens in one minute: the page stops opening on its own and waits for a tap.
- The log stays in this browser only (localStorage, last 1,000 opens). Nothing is sent anywhere. The hash never reaches the server.
- No personal data in this repository.

Source of truth: Tonos-HQ `widgets/app-launcher/go.html` (ticket 0023). Copy changes from there.
