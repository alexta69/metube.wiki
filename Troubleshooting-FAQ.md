MeTube is only a UI for [yt-dlp](https://github.com/yt-dlp/yt-dlp): most download problems are yt-dlp problems, and the fastest way to diagnose them is to run yt-dlp directly with the same options. To test inside the container:

```bash
docker exec -ti metube sh
cd /downloads
yt-dlp <url>
```

Once a set of yt-dlp flags works, translate it into `YTDL_OPTIONS` (see [yt-dlp options](yt-dlp-options)).

## "Sign in to confirm you're not a bot" / age-restricted / members-only videos

YouTube increasingly requires an authenticated session. Export your browser cookies and upload them via **Advanced Options → Upload Cookies** — see [Using browser cookies](Using-browser-cookies).

## Downloaded files are owned by root / permission errors

Set `PUID`/`PGID` to the user that should own the files (defaults are `1000`/`1000`), and `UMASK` if you need specific permissions. If you manage ownership yourself, set `CHOWN_DIRS=false`.

## Downloads fail immediately after working for months

Video sites change their layouts constantly; the fix is almost always a yt-dlp update. A new MeTube image is published automatically when a new yt-dlp stable is released — update your container (e.g. with [watchtower](https://github.com/nicholas-fedor/watchtower)). To get fixes earlier, follow the nightly channel via `YTDL_NIGHTLY_UPDATE_TIME`.

## The UI loads but downloads never start / no progress updates

MeTube uses WebSocket (Socket.IO) for real-time updates. If you're behind a reverse proxy, it must forward the `Upgrade`/`Connection` headers — see [Reverse proxy configurations](Reverse-proxy-configurations).

## Browser extension / bookmarklet requests are blocked

MeTube refuses requests sent from other websites unless their origin is listed in `CORS_ALLOWED_ORIGINS`. A bookmarklet runs on the page you click it from, so that site (e.g. `https://www.youtube.com`) has to be listed. Extensions need `CORS_ALLOWED_ORIGINS=*`. MeTube logs every refusal, naming the origin to add: `Refused cross-origin POST /add from https://www.youtube.com`.

**A bookmarklet stopped working after updating?** Before release 2026.09.25, MeTube queued downloads from unlisted sites anyway and only hid its reply, so a bookmarklet could seem to work without this setting. Since then those requests are refused, closing a hole that let any website you visited queue or delete downloads on your instance. Add the sites you use the bookmarklet on to `CORS_ALLOWED_ORIGINS`. See [Bookmarklets](Bookmarklets) and [Sending links to MeTube](Sending-links-to-MeTube).

## The UI stays greyed out, and the log refuses MeTube's own address

A log line like `Refused cross-origin POST /socket.io/ from http://192.168.1.100:6510: it was addressed to Host 192.168.1.100` names the address you open MeTube at, so it's not about bookmarklets. Over plain HTTP, browsers don't tell MeTube whether a request came from its own page, so MeTube compares the page's address with the `Host` header the request arrived with. A reverse proxy that rewrites `Host` makes the two disagree. nginx's `proxy_set_header Host $host` drops the port, for example, and nginx sends the upstream's name if you set no `Host` at all.

Fix it in the proxy: pass the original header with `proxy_set_header Host $http_host;` (or `X-Forwarded-Host`, which MeTube also checks). If you can't change the proxy, add the address to `CORS_ALLOWED_ORIGINS`, exactly as the log shows it, scheme and port included: `CORS_ALLOWED_ORIGINS=http://192.168.1.100:6510`. Serving MeTube over HTTPS also avoids it, because browsers then send the `Sec-Fetch-Site` header that settles the question directly.

## "Refusing to fetch internal host" (proxies and VPNs)

MeTube refuses URLs that resolve to private, loopback, link-local and other non-global addresses, which protects your network against SSRF: otherwise anyone who can reach your instance could make it fetch from internal hosts. A refused URL fails with `Refusing to fetch internal host "..."` or `Refusing to fetch internal address "..." for host "..."`.

**A proxy doesn't need an exception.** A proxy configured through the `proxy` option in `YTDL_OPTIONS` (or the `*_proxy` environment variables) is always reachable at its own host and port, wherever it lives. Nor do you need one for a proxy that resolves hostnames itself (an HTTP proxy, `socks5`, `socks5h` or `socks4a`): MeTube leaves those lookups to the proxy rather than resolving submitted URLs locally, so none leak and proxy-only hosts still work.

**Fake-IP proxy and VPN clients do.** A proxy/VPN client in Fake-IP mode (sing-box, Clash, Mihomo) resolves hosts to the `198.18.0.0/15` range, so every URL looks internal. Set `ALLOW_PRIVATE_ADDRESSES=true` for these. This disables the SSRF protection entirely, so only use it when you control the network.

Links to a service on your own network, such as a self-hosted Invidious instance, are refused for the same reason — see [yt-dlp plugins](yt-dlp-plugins#example-links-from-a-youtube-front-end-invidious-piped) for a way around it.

---

Something missing here? [Open an issue](https://github.com/alexta69/metube/issues).
