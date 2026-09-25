Bookmarklets let you send the currently open webpage to MeTube with one click from your bookmarks bar.

## Prerequisites

* **HTTPS:** if you're on an HTTPS page (e.g. youtube.com), your MeTube instance must be served over HTTPS too — either with `HTTPS=true` in the environment or behind an HTTPS reverse proxy (see [Reverse proxy configurations](Reverse-proxy-configurations)) — otherwise the browser blocks the request as mixed content.
* **CORS:** bookmarklets run in the context of the current page, so their requests to MeTube are cross-origin. Add the origins of the sites where you use the bookmarklet to the `CORS_ALLOWED_ORIGINS` environment variable, e.g. `CORS_ALLOWED_ORIGINS=https://www.youtube.com,https://www.vimeo.com`. MeTube refuses requests from sites that aren't listed. **Before release 2026.09.25 it queued the download anyway**, without confirming, so a bookmarklet that seemed to work without this setting stops working from that release onward. List them by name rather than using `*`. The bookmarklets below send credentials, so they reach an instance behind a login, and MeTube only accepts credentials from origins you have named. With `*` the download is still queued, but the browser hides MeTube's reply, so the bookmarklets report "No reply from metube" even when it worked.
* **Login cookies:** if your instance sits behind a login that uses a session cookie (Authelia, for example), the browser only sends that cookie from another site when it is set with `SameSite=None; Secure`. With the usual `SameSite=Lax` default the request arrives without it and the login blocks it. HTTP basic authentication does not have this limitation.

GitHub doesn't allow embedding JavaScript as a link, so create a new bookmark on your bookmarks bar manually and paste the code below as its URL. Change `metube.domain.com` to point to your MeTube instance.

## Chrome

Contributed by [kushfest](https://github.com/kushfest).

```javascript
javascript:!function(){xhr=new XMLHttpRequest();xhr.open("POST","https://metube.domain.com/add");xhr.withCredentials=true;xhr.onload=function(){if(xhr.status==200){alert("Sent to metube!")}else{alert("Send to metube failed: "+(xhr.responseText||xhr.status))}};xhr.onerror=function(){alert("No reply from metube. If the download does not appear, check the prerequisites on the Bookmarklets wiki page.")};xhr.send(JSON.stringify({"url":document.location.href,"quality":"best"}))}();
```

## Firefox

Contributed by [shoonya75](https://github.com/shoonya75).

```javascript
javascript:(function(){xhr=new XMLHttpRequest();xhr.open("POST","https://metube.domain.com/add");xhr.withCredentials=true;xhr.onload=function(){if(xhr.status==200){alert("Sent to metube!")}else{alert("Send to metube failed: "+(xhr.responseText||xhr.status))}};xhr.onerror=function(){alert("No reply from metube. If the download does not appear, check the prerequisites on the Bookmarklets wiki page.")};xhr.send(JSON.stringify({"url":document.location.href,"quality":"best"}))})();
```

## Toast notification variant

The above bookmarklets use `alert()` for notifications. This variant shows a toast instead (Chrome — for Firefox, replace the `!function(){...}()` wrapper with `(function(){...})()`):

```javascript
javascript:!function(){function notify(msg) {var sc = document.scrollingElement.scrollTop; var text = document.createElement('span');text.textContent=msg;var ts = text.style;ts.all = 'revert';ts.color = '#000';ts.fontFamily = 'Verdana, sans-serif';ts.fontSize = '15px';ts.backgroundColor = 'white';ts.padding = '15px';ts.border = '1px solid gainsboro';ts.boxShadow = '3px 3px 10px';ts.zIndex = '100';document.body.appendChild(text);ts.position = 'absolute'; ts.top = 50 + sc + 'px'; ts.left = (window.innerWidth / 2)-(text.offsetWidth / 2) + 'px'; setTimeout(function () { text.style.visibility = "hidden"; }, 1500);}xhr=new XMLHttpRequest();xhr.open("POST","https://metube.domain.com/add");xhr.withCredentials=true;xhr.onload=function() { if(xhr.status==200){notify("Sent to metube!")}else {notify("Send to metube failed: "+(xhr.responseText||xhr.status))}};xhr.onerror=function() { notify("No reply from metube. If the download does not appear, check the prerequisites on the Bookmarklets wiki page.")};xhr.send(JSON.stringify({"url":document.location.href,"quality":"best"}))}();
```

## Sending links from a YouTube front-end (Invidious, Piped)

A link copied from a self-hosted YouTube front-end, like `https://yt.example.com/watch?v=...`, may not be recognised by yt-dlp as a YouTube video. If your instance is behind a login, yt-dlp ends up on the login page and the download fails. Front-ends like these use the same link paths as YouTube, so you can have the bookmarklet send the YouTube link instead. In any of the bookmarklets above, replace `document.location.href` with:

```javascript
document.location.href.replace(location.host, 'www.youtube.com')
```

Add your front-end's origin (e.g. `https://yt.example.com`) to `CORS_ALLOWED_ORIGINS`, as for any site where you use a bookmarklet.

This only fixes links sent by the bookmarklet. To make every front-end link work, including pasted links and subscriptions, see the [yt-dlp plugins](yt-dlp-plugins#example-links-from-a-youtube-front-end-invidious-piped) page.
