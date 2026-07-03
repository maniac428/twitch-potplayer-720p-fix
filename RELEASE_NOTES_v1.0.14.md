# v1.0.14 - Live recovery tolerance

This release keeps the Korea-first CDN auto selection from v1.0.13 and adds
more tolerant recovery settings for temporary Twitch HLS stalls.

## Changes

- Added `--player-no-close` so Streamlink does not force-close PotPlayer when
  the stream process ends.
- Added `--hls-playlist-reload-attempts 10` to tolerate more temporary HLS
  playlist reload failures.
- Added `--stream-segmented-queue-deadline 10` so short segment gaps are not
  treated as dead streams too quickly.
- Kept the previous source-quality, Korea-first CDN, and stability defaults.

## Notes

- These settings do not increase the main playback buffer size.
- If a Twitch CDN fully stops responding, PotPlayer may still need the stream
  to be reopened with a fresh CDN path.
- PotPlayer itself is not modified by this release.
