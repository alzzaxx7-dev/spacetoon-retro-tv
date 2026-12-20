# Spacetoon Retro TV

[Turn on the TV](https://alzzaxx7-dev.github.io/spacetoon-retro-tv/)

An unofficial Arabic-language tribute built around surviving off-air material and broadcast fragments. The main channel cycles through roughly one hour of material, including station identifications, trailers, adverts, and programme fragments. The original transmitted order and a full-day recording have not been verified. The year labels reflect the archive descriptions; undated continuity is labelled as such in the guide.

- The in-page player tunes into the current part of a repeating schedule based on the clock. The guide uses Doha time.
- Change years or select a segment in the guide, then choose the live button to rejoin the clock-based schedule.
- Most browsers start muted. Use the sound button to turn on audio.
- No YouTube, Dailymotion, user accounts, or server to run. Public media is streamed from Internet Archive; nothing is mirrored to this repository.
- If the first URL fails, the player tries the item's standard download route, then tries another scheduled clip. It shows a retry prompt when no item is playable.

## Archive sources

- [Spacetoon recordings, SPTV era](https://archive.org/details/sbys-ton-daaayat-mnoaa-2006-1)
- [Spacetoon recordings, 2002–2005](https://archive.org/details/mnoaaat-msgl-mn-asbys-ton-aal-alnayl-sat-2002)
- [Adventure Planet adverts from early 2006](https://archive.org/details/stuff-spacetoon-aired-on-the-adventure-block-in-2006)

To preview changes locally, serve the directory with `python3 -m http.server 8000`. The clip lists in `index.html` store each clip's name, format category, archive date or range, measured duration, item ID, primary media URL, and fallback URL. After changing a source, test direct playback, seeking at tune-in, transition to the next clip, and mobile layout before publishing.
