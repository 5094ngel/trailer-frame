# trailer-frame

A single static page that lets a packaged TV app embed a YouTube trailer.

A packaged webOS app is served from `file://`, and YouTube refuses to embed into a `file://`
origin — a direct iframe renders "Video player configuration error". Serving one page over
http(s) fixes it: the app points an iframe at this page, and YouTube sees this host as the
origin instead.

The page also posts `{couchTrailer: "playing" | "ended" | "failed"}` to its parent, so the app
can keep showing artwork until the picture genuinely starts rather than revealing a black
rectangle on a timer.

## Use

    <this page>/?id=<youtube id>&mute=0

`id` must match `^[A-Za-z0-9_-]{6,20}$`; anything else is ignored rather than placed in a URL.
`mute=0` plays with sound, anything else stays muted. No other data is sent — no title, no
profile, no account.

## Licence

MIT. No affiliation with YouTube or Google.
