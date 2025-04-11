Here you can find various useful configurations that can be set via the `YTDL_OPTIONS` and `YTDL_OPTIONS_FILE` environment variables.

### English subtitles & chapter marks, permissions, modification timestamp

Embeds English subtitles and chapter markers (for videos that have them), changes the permissions on the downloaded video, and sets the file modification timestamp to the date of when it was downloaded.

```json
{"writesubtitles":true,"subtitleslangs":["en","-live_chat"],"updatetime":false,"postprocessors":[{"key":"Exec","exec_cmd":"chmod 0664","when":"after_move"},{"key":"FFmpegEmbedSubtitle","already_have_subtitle":false},{"key":"FFmpegMetadata","add_chapters":true}]}
```

### Automatically marking MeTube downloads with SponsorBlock chapters

Mimics the command `yt-dlp --sponsorblock-mark sponsor,selfpromo,intro,outro,poi_highlight`.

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
                     "remove_sponsor_segments":"set()",
                     "sponsorblock_chapter_title": "'[SponsorBlock]: ''%(category_names)l'"},
                    {"add_chapters": true,
                     "add_infojson": "none",
                     "add_metadata": false,
                     "key": "FFmpegMetadata"}]}
```
