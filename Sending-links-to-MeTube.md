Several integrations let you send URLs to MeTube from wherever you are, instead of pasting them into the UI.

## Prerequisites for browser integrations

Browser extensions and bookmarklets send their requests from another site, so MeTube has to be told to accept them:

* **CORS:** list the allowed origins, comma-separated, in `CORS_ALLOWED_ORIGINS`. When it is unset or empty, MeTube refuses every cross-origin request. `*` allows all origins — but it also lets any site you visit send downloads to your instance, so prefer naming origins. Naming them explicitly also lets them send credentials (a login cookie, or the `Authorization` header a reverse proxy checks), which `*` does not. MeTube logs every refusal, naming the origin to add.
* **HTTPS:** if you're on an HTTPS page, your MeTube instance must be served over HTTPS too — with `HTTPS=true` or behind an HTTPS reverse proxy (see [Reverse proxy configurations](Reverse-proxy-configurations)) — or the browser blocks the request as mixed content.

## Browser extensions

Extensions add a right-click menu entry that sends a video straight to MeTube. Since extensions request from their own origin, set `CORS_ALLOWED_ORIGINS=*`.

* **Chrome:** contributed by [Rpsl](https://github.com/rpsl) — install from the [Chrome Webstore](https://chrome.google.com/webstore/detail/metube-downloader/fbmkmdnlhacefjljljlbhkodfmfkijdh) or [from sources](https://github.com/Rpsl/metube-browser-extension).
* **Firefox:** contributed by [nanocortex](https://github.com/nanocortex) — install from [Firefox Addons](https://addons.mozilla.org/en-US/firefox/addon/metube-downloader) or get sources [here](https://github.com/nanocortex/metube-firefox-addon).

## Bookmarklets

Bookmarklets send the currently open page to MeTube with one click. Add the origins of the sites where you use them to `CORS_ALLOWED_ORIGINS`, e.g. `https://www.youtube.com,https://www.vimeo.com`. If your instance sits behind authentication, list the origins individually rather than using `*` — only named origins are allowed to send credentials.

The code (Chrome and Firefox variants, contributed by [kushfest](https://github.com/kushfest) and [shoonya75](https://github.com/shoonya75)) is on the [Bookmarklets](Bookmarklets) page.

## iOS Shortcut

[rithask](https://github.com/rithask) created an [iOS shortcut](https://www.icloud.com/shortcuts/66627a9f334c467baabdb2769763a1a6) for sending URLs to MeTube from Safari's share menu; it prompts for your instance address on first use.

## Android

[sagheerys](https://github.com/sagheerys) created [MeTube Mobile](https://github.com/sagheerys/metube-mobile), two apps that take links from Android's share menu: Lite pulls finished downloads to the phone and removes them from the server, Super keeps them on the server and streams them.

## Windows

The same project also has [MeTube Ember](https://github.com/sagheerys/metube-mobile), a Windows desktop app. Its browser button opens the page you are on in Ember, ready to send to MeTube, and it plays and searches what the server has downloaded.

## Raycast

[dotvhs](https://github.com/dotvhs) has created an [extension for Raycast](https://www.raycast.com/dot/metube) for adding videos to MeTube directly from Raycast.

## Building an integration

An integration adds a download with a JSON `POST` to `/add`. Only `url` is required; on its own it downloads the video at the best quality. To choose what to download, send the same fields MeTube's form sends:

```json
{"url": "https://www.youtube.com/watch?v=...", "download_type": "audio", "format": "mp3", "quality": "320"}
```

`GET /formats` lists everything those fields accept: the download types, and for each one the codecs, formats, qualities and other settings that apply to it, with labels and defaults. Each key is named after the `/add` field it describes. MeTube's own form is built from the same list, so a client that reads it instead of hardcoding the options keeps up as options change. Subtitle languages are suggestions only; any language tag is accepted.

---

Built another integration? [Open an issue](https://github.com/alexta69/metube/issues) with a link and a short description, and it will be listed here.
