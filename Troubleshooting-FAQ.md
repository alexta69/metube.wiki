MeTube is only a UI for [yt-dlp](https://github.com/yt-dlp/yt-dlp): most download problems are yt-dlp problems, and the fastest way to diagnose them is to run yt-dlp directly with the same options. To test inside the container:

```bash
docker exec -ti metube sh
cd /downloads
yt-dlp <url>
```

Once a set of yt-dlp flags works, translate it into `YTDL_OPTIONS` (see [Configuring yt-dlp options](https://github.com/alexta69/metube#%EF%B8%8F-configuring-yt-dlp-options) in the README).

## "Sign in to confirm you're not a bot" / age-restricted / members-only videos

YouTube increasingly requires an authenticated session. Export your browser cookies and upload them via **Advanced Options → Upload Cookies** — see [Using browser cookies](https://github.com/alexta69/metube#-using-browser-cookies) in the README.

## Downloaded files are owned by root / permission errors

Set `PUID`/`PGID` to the user that should own the files (defaults are `1000`/`1000`), and `UMASK` if you need specific permissions. If you manage ownership yourself, set `CHOWN_DIRS=false`.

## Downloads fail immediately after working for months

Video sites change their layouts constantly; the fix is almost always a yt-dlp update. A new MeTube image is published automatically when a new yt-dlp stable is released — update your container (e.g. with [watchtower](https://github.com/nicholas-fedor/watchtower)). To get fixes earlier, follow the nightly channel via `YTDL_NIGHTLY_UPDATE_TIME`.

## The UI loads but downloads never start / no progress updates

MeTube uses WebSocket (Socket.IO) for real-time updates. If you're behind a reverse proxy, it must forward the `Upgrade`/`Connection` headers — see [Reverse proxy configurations](Reverse-proxy-configurations).

## Browser extension / bookmarklet requests are blocked

MeTube refuses requests sent from other websites unless their origin is listed in `CORS_ALLOWED_ORIGINS`. A bookmarklet runs on the page you click it from, so that site (e.g. `https://www.youtube.com`) has to be listed. Extensions need `CORS_ALLOWED_ORIGINS=*`. MeTube logs every refusal, naming the origin to add: `Refused cross-origin POST /add from https://www.youtube.com`.

**A bookmarklet stopped working after updating?** Before release 2026.09.25, MeTube queued downloads from unlisted sites anyway and only hid its reply, so a bookmarklet could seem to work without this setting. Since then those requests are refused, closing a hole that let any website you visited queue or delete downloads on your instance. Add the sites you use the bookmarklet on to `CORS_ALLOWED_ORIGINS`. See [Bookmarklets](Bookmarklets) and the [Sending links to MeTube](https://github.com/alexta69/metube#-sending-links-to-metube) section in the README.

---

Something missing here? [Open an issue](https://github.com/alexta69/metube/issues).
