Here you can find various useful configurations that can be set via the `YTDL_OPTIONS` and `YTDL_OPTIONS_FILE` environment variables, or as presets. For how global options, presets and per-download overrides combine, see [yt-dlp options](yt-dlp-options).

### English subtitles & chapter marks, permissions, modification timestamp

Embeds English subtitles and chapter markers (for videos that have them), changes the permissions on the downloaded video, and sets the file modification timestamp to the date of when it was downloaded.

```yaml
    environment:
      - 'YTDL_OPTIONS={"writesubtitles":true,"subtitleslangs":["en","-live_chat"],"updatetime":false,"postprocessors":[{"key":"Exec","exec_cmd":"chmod 0664","when":"after_move"},{"key":"FFmpegEmbedSubtitle","already_have_subtitle":false},{"key":"FFmpegMetadata","add_chapters":true}]}'
```

### Embed metadata and a cover image in **video** downloads

Contributed by [@PikuZheng](https://github.com/PikuZheng).

NOTE: May cause errors for non-Youtube videos.

```yaml
    environment:
      - 'YTDL_OPTIONS={ "ignoreerrors":true, "writethumbnail":true, "postprocessors":[  {"key":"FFmpegMetadata","add_metadata":true,"add_chapters":true,"add_infojson":"if_exists"}, {"key":"EmbedThumbnail"}]}'
```

> ⚠️ **Do not apply this to audio downloads.** Picking Audio in the UI already
> writes tags and embeds a cover image, and the `writethumbnail` above *switches that off* — see
> [What MeTube already sets for you](#what-metube-already-sets-for-you). To use
> this for video only, define it as a named preset via `YTDL_OPTIONS_PRESETS`
> instead of setting it globally.

### Automatically marking MeTube downloads with SponsorBlock chapters

Contributed by [@loomweaver](https://github.com/loomweaver).

Mimics the command `yt-dlp --sponsorblock-mark sponsor,selfpromo,intro,outro,poi_highlight`.

NOTE: due to the complex usage of quotes here (both `"` and `'` are used), it's advisable to put it in a file and point `YTDL_OPTIONS_FILE` to it, rather than trying to configure it via `YTDL_OPTIONS`.

```json
{"postprocessors": [{"api":"https://sponsor.ajay.app/","categories": ["intro",
                                    "outro",
                                    "poi_highlight",
                                    "selfpromo",
                                    "sponsor"],
                     "key": "SponsorBlock",
                     "when": "after_filter"},
                    {"force_keyframes":false,
                     "key": "ModifyChapters",
                     "remove_chapters_patterns": [],
                     "remove_ranges": [],
                     "remove_sponsor_segments": [],
                     "sponsorblock_chapter_title": "'[SponsorBlock]: ''%(category_names)l'"},
                    {"add_chapters": true,
                     "add_infojson": "none",
                     "add_metadata": false,
                     "key": "FFmpegMetadata"}]}
```

## Notifications on download completion

The image includes `curl`, and yt-dlp's `Exec` postprocessor runs a command
after each successful download — enough for ntfy, Gotify, Pushover, Telegram,
webhooks, etc.:

    YTDL_OPTIONS={"postprocessors":[{"key":"Exec","exec_cmd":"curl -s -d 'Downloaded: ' -d %(title)q https://ntfy.sh/YOUR_TOPIC","when":"after_move"}]}

`exec_cmd` supports the full yt-dlp output-template syntax (`%(title)q`,
`%(filepath)q`, ...). To make notifications opt-in per download instead of
global, define it as a named preset via `YTDL_OPTIONS_PRESETS`.

Note: postprocessors only run on **success** — there is currently no hook for
failed downloads.

## Running a script once the queue is empty

`Exec` runs after every download. To run something once per batch instead, such
as a Plex or Jellyfin library scan, have it start a script that waits until
MeTube's queue is empty. Save this as `after-queue.sh` in a folder on the host:

```sh
#!/bin/sh
# Runs the command at the bottom once, after MeTube's queue has emptied.
METUBE=http://localhost:8081   # add your URL_PREFIX, if you set one

if [ "$1" != --wait ]; then
    # Called by yt-dlp: hand over to a background copy, so the download can finish.
    setsid sh "$0" --wait >/dev/null 2>&1 &
    exit 0
fi

queue_is_empty() {
    curl -fsS --noproxy '*' "$METUBE/history" |
        python3 -c 'import json, sys; sys.exit(bool(json.load(sys.stdin)["queue"]))'
}

# The lock keeps this to one waiting copy. It is released before the command
# runs, so a download that finishes during the command starts a new wait.
(
    flock -n 9 || exit 1
    until sleep 10; queue_is_empty; do :; done
) 9>/tmp/after-queue.lock || exit 0

curl -fsS -X POST -H 'Authorization: MediaBrowser Token="YOUR_API_KEY"' http://jellyfin:8096/Library/Refresh
```

Replace the last line with your own command. For Plex, that is:

    curl -fsS "http://plex:32400/library/sections/all/refresh?X-Plex-Token=YOUR_TOKEN"

Mount the folder into the container, for example with
`-v /path/to/scripts:/scripts:ro`, and set:

    YTDL_OPTIONS={"postprocessors":[{"key":"Exec","exec_cmd":"sh /scripts/after-queue.sh","when":"after_move"}]}

- The queue is checked every 10 seconds, so the command runs up to about 10
  seconds after the last download ends.
- It also runs if some of the downloads failed, but not if all of them did.
- A scheduled live stream counts as queued, so it holds the command back until
  the stream has been recorded or canceled.
- If you serve MeTube over HTTPS, use `https://` in `METUBE` and add `-k` to the
  first `curl`.

## Using --parse-metadata (MetadataParser) from JSON

yt-dlp's `--parse-metadata` normally builds Python tuples that JSON can't
express. Use the `MetadataFromField` postprocessor instead — it takes plain
`"FROM:TO"` strings and behaves identically. For example, to clear the
description (the equivalent of `--parse-metadata ":(?P<meta_description>)"`):

    YTDL_OPTIONS={"postprocessors":[{"key":"MetadataFromField","formats":[":(?P<meta_description>)"],"when":"pre_process"}]}

Each entry in `formats` is one `FROM:TO` expression, exactly as you would
write it on the yt-dlp command line.

## Download video and extract audio in one go

`keepvideo` plus `FFmpegExtractAudio` gives you both the video file and an
audio file from a single download:

    YTDL_OPTIONS={"keepvideo":true,"postprocessors":[{"key":"FFmpegExtractAudio","preferredcodec":"mp3"}]}

To convert the video container instead (e.g. everything as MKV):

    YTDL_OPTIONS={"postprocessors":[{"key":"FFmpegVideoConvertor","preferedformat":"mkv"}]}

(Note: yt-dlp's option is really spelled `preferedformat`, with one `r`.)
Define these as named presets via `YTDL_OPTIONS_PRESETS` to pick them
per-download in the UI instead of applying them globally.

## What MeTube already sets for you

MeTube builds part of the yt-dlp configuration itself from what you pick in the
UI, then merges your `YTDL_OPTIONS` on top. Options it already handles are best
left out of `YTDL_OPTIONS` — setting them again is at best redundant, and in one
case actively harmful.

Picking **Audio** makes MeTube add some of this, depending on the **Tags** choice
next to the format:

| Option | Purpose | With cover (default) | No cover | None |
|---|---|:---:|:---:|:---:|
| `FFmpegExtractAudio` | extract to your chosen format and quality | ✓ | ✓ | ✓ |
| `writethumbnail` | download the cover image | ✓ | | |
| `FFmpegThumbnailsConvertor` | convert the cover to jpg **before** embedding | ✓ | | |
| `FFmpegMetadata` | write tags | ✓ | ✓ | |
| `EmbedThumbnail` | embed the cover | ✓ | | |

`wav` can't carry tags, so it only ever gets `FFmpegExtractAudio`. With format
**Auto**, the audio keeps the codec the site served, moved into a container that can
hold tags where needed; with Tags **None** it is saved exactly as served.

Picking **Video** adds no postprocessors at all, which is why the metadata
recipe above is useful there and unnecessary for audio.

> ⚠️ **The `writethumbnail` trap.** MeTube adds the tagging part of that chain
> only when `writethumbnail` is *absent* from your options: the check looks at
> whether the key is present rather than at its value — so setting it to
> **`true`** switches the chain off just the same as `false`:
>
> ```
> Audio + mp3, no YTDL_OPTIONS        -> ExtractAudio, ThumbnailsConvertor, Metadata, EmbedThumbnail
> Audio + mp3, "writethumbnail": true -> ExtractAudio
> ```
>
> Without `FFmpegThumbnailsConvertor` the cover stays in its original format
> (webp, from YouTube). Embedding that into an mp3 fails with *"Supported
> filetypes for thumbnail embedding are: mp3..."*, or leaves the image sitting
> next to the audio file as a separate `.webp`. If cover art has stopped working
> on your audio downloads, this is almost always why — remove `writethumbnail`
> from `YTDL_OPTIONS`. To leave out cover art or tags on purpose, use the **Tags**
> choice instead.

## Converting a yt-dlp command line into JSON

yt-dlp ships [`devscripts/cli_to_api.py`](https://github.com/yt-dlp/yt-dlp/blob/master/devscripts/cli_to_api.py),
which turns command-line flags into the API options that `YTDL_OPTIONS` expects.
It is the right starting point, but **do not paste its output in wholesale** — it
emits everything, including the keys MeTube manages from the UI. Delete those and
keep only what remains.

For example, a square-cropped cover image:

```
yt-dlp -x --audio-format mp3 --embed-thumbnail --convert-thumbnail jpg \
  --ppa "EmbedThumbnail+ffmpeg_o:-c:v mjpeg -vf crop=\"'if(gt(ih,iw),iw,ih)':'if(gt(iw,ih),ih,iw)'\""
```

The converter turns that into a block containing `format`, `writethumbnail`,
`final_ext`, `FFmpegExtractAudio`, `FFmpegThumbnailsConvertor` and
`EmbedThumbnail` — every one of which MeTube already does when you pick Audio +
mp3 with Tags left on **With cover**, and one of which (`writethumbnail`) would
break it. The only part MeTube
does not provide is the postprocessor argument, so that is all you need:

```json
{
  "postprocessor_args": {
    "embedthumbnail+ffmpeg_o": [
      "-c:v", "mjpeg",
      "-vf", "crop='if(gt(ih,iw),iw,ih)':'if(gt(iw,ih),ih,iw)'"
    ]
  }
}
```

The `--ppa` prefix becomes the lowercased key `embedthumbnail+ffmpeg_o`, and the
arguments become a list rather than a single string, which removes the shell
quoting problem entirely.
