# Synced Watch Together Rooms on FMovies

**[Watch Together on FMovies](https://fmoviesapp.bond/watch-together)** lets multiple friends watch movies or TV episodes together from any mobile or desktop browser.

- **Room Lifecycle:** Hosts generate a shareable `?party=CODE` link from the in-player **Party** drawer.
- **Real-Time Transport:** Clients subscribe to `/api/party/:code/events` over Server-Sent Events (SSE) with keep-alive heartbeats and automatic drift correction.
- **Live Group Chat:** Real-time messages, reactions, and host playback controls stay in sync without installing extensions.

Visit **[https://fmoviesapp.bond/](https://fmoviesapp.bond/)** to try creating a Watch Together room.
