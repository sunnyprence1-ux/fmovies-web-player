# FMovies — Web Media Hub, Multi-Audio Player & Watch Together

Official documentation and architecture overview for **[FMovies](https://fmoviesapp.bond/)**, a responsive dark-cinema web media portal featuring adaptive HLS/MP4 playback, real-time server-side multi-audio language switching, and synced Watch Together group viewing rooms.

**Live Website:** https://fmoviesapp.bond/

## Key Pages & Guides
- **Main Catalog & Search:** [FMovies Home](https://fmoviesapp.bond/)
- **HD Movies Directory:** [FMovies Movies](https://fmoviesapp.bond/movies)
- **TV Series & Episodes:** [FMovies Series](https://fmoviesapp.bond/series)
- **Trending 2026 Releases:** [FMovies Trending](https://fmoviesapp.bond/trending)
- **Synced Watch Parties:** [Watch Together Rooms & Live Chat](https://fmoviesapp.bond/watch-together)
- **Multi-Audio Switching:** [Dual-Audio & MKV Language Switcher Guide](https://fmoviesapp.bond/multi-audio)
- **FAQ & Technical Overview:** [FMovies FAQ](https://fmoviesapp.bond/faq)

## Technical Highlights
1. **Real-Time Multi-Audio Remuxing ([Guide](./docs/multi-audio.md))**
   - Uses `ffprobe` stream inspection paired with on-demand fragmented-MP4 FFmpeg remuxing so viewers can switch embedded audio languages (such as Hindi, English, Tamil, Japanese) directly inside the browser video player without re-encoding video frames.
2. **Synchronized Watch Together Rooms ([Architecture](./docs/watch-together.md))**
   - Generates 6-character room invite codes (`?party=CODE`) powered by Server-Sent Events (SSE) for sub-second play, pause, seek, episode switch, and live group chat synchronization.
3. **Open SEO & Cloud Sync**
   - Server-rendered catalog hubs and title metadata paired with optional Firebase Google Sign-In for personal cross-device Watchlist and resume-playback history sync.
