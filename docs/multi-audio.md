# Multi-Audio MKV & HLS Track Switching on FMovies

Browser `<video>` elements natively decode standard single-audio MP4/HLS streams, whereas dual-audio or multi-track MKV containers often expose only the first track in mobile browsers.

**[FMovies Multi-Audio Architecture](https://fmoviesapp.bond/multi-audio)** solves this cleanly:
- Inspects embedded audio and text subtitle streams (`codec`, `language`, channel layout).
- Remuxes video (`-c:v copy`) plus the selected audio stream (`-map 0:a:<index>`) into fragmented MP4 for instant playback across mobile and desktop browsers.
- Extracts embedded text subtitles cleanly into WebVTT tracks on demand.

Explore live examples at **[FMovies](https://fmoviesapp.bond/)**.
