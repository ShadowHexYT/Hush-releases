# Hush for Spotify

Hush adds custom layouts, listening stats, synced lyrics, and playlist tools to Spotify on Windows and Apple silicon Macs. Hush Manager installs the mod, keeps it up to date, and can put Spotify back the way it was. Hush works on its own. Spicetify is optional.

## Install

Start with the desktop version of [Spotify](https://www.spotify.com/download/). Open it and sign in once. Then get [the latest Hush Manager release](https://github.com/ShadowHexYT/Hush-releases/releases/latest).

- **Windows x64** uses the download ending in `_x64-setup.exe`. Run it and open Hush Manager. Use Spotify from spotify.com if you currently have the Microsoft Store edition.
- **Apple silicon Macs** use the download ending in `_aarch64.dmg`. Open the disk image, drag Hush Manager to Applications, and open it. The app is self-signed. If macOS asks, review the app in System Settings under Privacy & Security. Hush Manager needs App Management permission to change Spotify.

Choose **Install Hush**. The first install backs up Spotify and can restart it. Look for the Hush button in Spotify's top bar.

## Make a playlist

Select **Make a playlist** on an artist page, then choose a new playlist or one you can edit. Hush combines single and album copies, highlights songs you like or play often, and skips tracks already in your destination.

- **Full list** lets you search by song, artist, album, or year. Click a release to select its songs or Shift-click to select a range. Open **Show** and choose **Picked songs** to review what will be saved.
- **Three at a time** lets you use **1**, **2**, and **3** to pick songs, **Enter** to advance or finish, and **Backspace** to go back.
- **Ctrl+Z** undoes the last pick. **Ctrl+Shift+Z** redoes it. Use **Cmd** on Mac. If you close an edited picker by accident, choose **Reopen** within 15 seconds. If saving stops partway through, retry in the same picker to continue where you left off.

You can turn off automatic likes for songs you add to playlists in Hush settings.

## Play, queue, or save a mix

Press **Ctrl+K** on Windows or **Cmd+K** on Mac. Try one of these commands.

| Command | Result |
| --- | --- |
| `play top 20 from here` | Play your most played songs from the open playlist, artist, album, or Liked Songs. |
| `shuffle unplayed limit 15 from liked` | Pick up to 15 songs you haven't played. |
| `queue score >= 8 year 2020-2024 limit 10 from here` | Queue up to 10 songs in that score and release range. |
| `save played not played in 90 days from liked as Rediscover` | Make a new playlist of songs you know but haven't heard lately. |

Omit the source to use Liked Songs. You can also name a playlist or an artist you've played. Queue commands add up to 100 songs at once.

## More in Hush

- Customize Home, the player, the sidebar, the Now Playing panel, themes, and cover colors. Use the pencil to choose what stays visible.
- Get listening history, scores, song notes, tags, levels, achievements, and a personal Wrapped for different time periods.
- Use Hush Stage for full-screen synced lyrics. Translation and romanization are optional.
- Sort and filter song lists, keep a search as a smart playlist, find duplicates, shuffle without repeats, loop a section, or set a sleep timer.
- Find **Playlist backups** in Settings. Hush keeps up to 10 versions per playlist you own on that computer. **Back up now** checks the complete order. Restoring creates a separate playlist. If a batch fails, choose **Resume restore** in that view.

## Updates, data, and removal

**Keep Hush working** lets the background helper check for updates and repair Hush after a Spotify update. When Hush offers **Reload**, choose it when you're ready or wait for the next time Spotify opens.

Stats are tied to your Spotify account. If sync is enabled, leave the private **Hush Sync** playlist intact. You can export a backup under **Settings** in **Your data**. Lyric lookup may send track details to LRCLIB. Enabling translation sends lyric text to Google Translate. Genre lookup sends artist names to MusicBrainz.

To go back to stock Spotify, open Hush Manager's menu and choose **Restore normal Spotify**. Your Hush stats are kept.
