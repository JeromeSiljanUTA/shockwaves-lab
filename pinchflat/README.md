# Pinchflat

yt-dlp subscription manager. Watches YouTube channels/playlists, downloads new
videos, writes them into the audiobookshelf podcast library so they show up as
normal podcasts — YouTube-hosted shows, which are ad-free compared to their
RSS releases.

- `ghcr.io/kieraneglin/pinchflat:latest`, UI on port 8945
- Config (SQLite DB, logs, source images): `volumes/pinchflat/config`
- Media: `volumes/pinchflat/downloads`, bind-mounted into audiobookshelf as
  `/ytpodcasts`

Everything else in Pinchflat is configured in its web UI; config is not
declarative, so the settings below have to be re-entered if the DB is lost.

## Setup

```sh
sudo mkdir -p volumes/pinchflat/{config,downloads}
make up SERVICE=pinchflat
make restart SERVICE=audiobookshelf      # picks up the new /ytpodcasts mount
```

Then, once:

1. audiobookshelf → library → edit the podcast library → add folder
   `/ytpodcasts`. It must be a separate *folder* on the library, not a subdir of
   `/podcasts`: podcast library items are keyed on the top-level directory of a
   library folder, so nesting would collapse every channel into one podcast.
2. Create a media profile (see below), then add sources (channels) with it.
The vhost lives in the nixos repo (`hosts/NEMESIS/configuration.nix`):
`pinchflat.nemesis.home.arpa` → `127.0.0.1:8945`. DNS needs nothing —
`*.nemesis.home.arpa` is a dnsmasq wildcard on MIRAGE.

## Media profile for audiobookshelf

| setting | value | why |
|---|---|---|
| preferred resolution | Audio Only | runs yt-dlp `-x`, no video track |
| media container | `m4a` | ABS supports it and thumbnail embedding is reliable (`webm`/`opus` is not) |
| embed metadata | on | yt-dlp writes `title`, `description`, `date`; ABS maps those to episode title, description and `publishedAt` — without a date tag every episode sorts arbitrarily |
| embed thumbnail | on | ABS extracts it as the podcast cover when the folder has no `cover.jpg` |
| sponsorblock | Remove | `sponsor`, `selfpromo` — this is the actual ad stripping. Only works where viewers submitted segments |
| shorts | exclude | |
| output template | `/{{ source_custom_name }}/{{ upload_yyyy_mm_dd }} - {{ title }} [{{ id }}].{{ ext }}` | flat per-channel files; `{{ source_custom_name }}` defaults to the channel name, which becomes the podcast title. Don't use the default template — it puts each video in its own subfolder |

Per source, also set:

- **index frequency**: defaults to 1440 min (24 h). 60 is reasonable.
- **custom name**: defaults to the channel name; this is the podcast title and
  the output directory.
- retention (`Automatically delete old media`) if the channels are chatty.

## Gotchas

- audiobookshelf's watcher scans the new file ~10 s after it appears; yt-dlp
  writes `.part` files in the same directory, which ABS ignores (unsupported
  extension), so no partial-file scans.
- Drop a `cover.jpg` into `downloads/<Channel>/` for a proper podcast cover;
  ABS prefers it over embedded art.
- Channels that need cookies (age-restricted, members-only) can be configured
  per source. yt-dlp is baked into the image at build time, so an image update
  is what refreshes it.
- `EXPOSE_FEED_ENDPOINTS=true` additionally serves a per-source podcast RSS at
  `/sources/<uuid>/feed.xml` — useful for testing with a podcast app, but ABS
  reads the files directly so it is not needed. Feed URLs are built from the
  request host (`podcast_controller.ex:24`), so they work through the vhost.
