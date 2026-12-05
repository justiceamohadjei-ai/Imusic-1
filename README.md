# iMUSIC

**Your sound. Your world.** An installable music-player MVP by AMOH STUDIOS.

## Included in this first version
- Responsive music-library interface for desktop and mobile
- Play, pause, previous/next, seek and volume controls
- Add audio files from your device and play them in the browser
- Like songs and search the local catalogue
- Artist-provided lyrics, including timestamped lines in `[mm:ss.xx] lyric text` format, with karaoke-style highlighting
- Installable PWA shell and cached app interface

## Run locally
Open `index.html` in a browser, or serve this folder with any static web server. Deploy the repository to Vercel as a static site (no build command; output directory is the repository root).

## Important MVP limitations
This is a **local-device prototype**, not yet a multi-user streaming platform. Audio files are selected from the user's device and played locally; their object URLs do not survive a page reload. Song metadata and liked-song indices are stored locally. Artist accounts, secure cloud uploads, public streaming URLs, cross-device libraries, server-side playlists, payments, and moderation are not connected yet. Those require a backend such as Supabase (Auth, Database and Storage), access policies, and deployment environment configuration.

Only upload audio and lyrics you own or are authorized to distribute. The app does not scrape Spotify or other services for copyrighted lyrics.

## Brand
AMOH STUDIOS — FROM AFRICA TO THE WORLD, WE CREATE THE FUTURE.
