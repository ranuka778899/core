# Swara Music

A free music streaming web app, styled like a modern music player. Everything in it is free and legal to stream:

- **Songs, albums and playlists** from [Audius](https://audius.co), a free platform where artists upload their own music. Tracks stream at the highest quality the artist uploaded. Paid or locked tracks are hidden.
- **Live radio** from thousands of stations worldwide (including Sri Lanka and India), listed by [Radio Browser](https://www.radio-browser.info).

You don't need an account, an API key or a server.

## Features

- Listen now: top picks, top songs this week, popular playlists, rising artists, live radio
- Browse 24 genres with weekly, monthly and all-time charts
- Search across songs, artists, playlists and radio stations
- Full-screen player with blurred artwork, Up next queue, shuffle, repeat (all or one), volume and a sleep timer
- Liked songs, your own playlists and listening history, saved in your browser
- Lock-screen, headphone and car controls (Media Session API)
- Installable on your phone's home screen (PWA), with light and dark themes
- Keyboard shortcuts: Space plays or pauses, ← and → skip 10 seconds, Shift with ← or → changes song, L likes a song, / opens search

## Run it

Pick any one of these options:

1. **Open the file directly:** double-click `index.html`. Everything works except the "install as app" option.
2. **Run a local server** to test the install option on your computer:
   ```bash
   cd free_music_app
   python3 -m http.server 8000
   ```
   Then open http://localhost:8000.
3. **Put it online for free** so you can use it on your phone. Upload this folder to GitHub Pages, Netlify or Cloudflare Pages. Then open the link on your phone and choose **Add to Home Screen**.

## Note on mainstream music

Major-label songs (the catalog in Apple Music or Spotify) need paid licenses, so no free app can stream them legally. Swara plays only music that artists and stations make free to stream.
