# Requiem

*Sound beyond silence.*

A dark, gothic music player for Windows. Search any song, build playlists, read synced lyrics, and show what you're listening to on Discord. Songs stream through YouTube's player, and Requiem can also play your own music files.

![Requiem](screenshot.png)

## Download and install

1. Open the [**Releases page**](https://github.com/Vyrzou/Requiem-App/releases/latest).
2. Download one of these:
   - **`Requiem-Setup-x.y.z.exe`** (recommended). Installs Requiem for your user account in a few seconds and adds it to the Start menu and desktop. No admin rights needed.
   - **`Requiem-Portable-x.y.z.exe`**. A single file that runs without installing. Put it anywhere, for example on a USB stick.
3. Run it. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. Requiem isn't code-signed, because a signing certificate costs money every year. The warning goes away after the first run.

There's nothing else to set up. Discord status, the taskbar widget and everything else work straight away.

**Requirements:** Windows 10 or 11 (64-bit) and an internet connection for streaming.

## Features

- **Music playback.** Search songs, albums and artists, with cover art and details from Apple Music. Filter results to Songs, Albums or Artists, and sort by Relevance, Popular, Most played (by you), Played before, Newest, Oldest or A to Z. Playback includes crossfade, shuffle, repeat, speed control, a sleep timer and autoplay of similar songs.
- **Daily Discover and Forgotten Favorites.** Daily Discover finds new songs like the ones you love, fresh every day. Forgotten Favorites brings back songs you played a lot but haven't heard in a while.
- **Offline mode.** Covers, lyrics and pages you've opened (searches, albums, artists, charts) are saved on your PC, so Requiem still looks right without internet. Your own music files play offline; songs from YouTube need the internet, so Requiem skips ahead to your files and shows a small **Offline** sign. **Settings → Offline** shows how much is saved and can clear it.
- **Profiles and friends.** Press the round button at the top right to make a free Requiem account (just a username and password, no email). Your profile shows your picture, name, top artists and songs, and the playlists you pick. Click any part of it in **Edit profile** to change its colour, picture or font. Follow friends to see what they're playing and open their playlists. You choose who can see your profile.
- **Jams: listen together.** Press the people button next to the volume and choose **Start a Jam**. Give it a name if you like (Crypt, Lounge, anything). Friends join with your invite link, the 6-letter code, or the **Join Jam** button on your Discord status. Everyone hears the same song at the same moment.
  - **Add songs:** anyone can add to the shared queue, which holds up to 1000 songs. Use **Add to Jam** in a song's menu, add a whole playlist or album, or drag songs and playlists onto the Jam button or Up next. Each song shows who added it.
  - **Pause just for you:** pausing stops only your music while the Jam keeps going. Press play to catch up with everyone.
  - **Host controls:** the host can **Pause for everyone**, turn on **Pause button pauses everyone**, keep playback to themselves, rename the Jam, remove people, or click **Make host** to hand the Jam to someone else.
  - **Likes and profiles:** when someone likes a Jam song, everyone sees it, and the song shows a heart with their face. Click anyone in the Jam to open their profile.
  - **On Discord:** your status shows the Jam's name and how many people are listening.
- **Share playlists, with notes.** Right-click a playlist and choose **Share playlist**: it's copied straight away, ready to paste in Discord or any chat. Small playlists go as a short code, big ones as a `.requiem` file, so any size works. Your friend pastes it into Requiem (or drops the file on it), adds their own notes, and can share it back; your copy then picks up their new songs and notes.
- **Song notes.** Right-click a song in a playlist and choose **Add a note**. Hover a song to read its notes as little sticky notes, and they pop up when the song plays. Turn them off, or set your name, in **Settings → Notes and sharing**.
- **Playlists your way.** Drag any song (from Home, Search, the charts, the queue or the song playing) onto a playlist in the sidebar or on Home. Under every playlist, **Find songs for this playlist** searches and adds songs right there. Playlist colors include a custom color, and **Settings → Font** changes the lettering.
- **Share links.** **Copy link** (in a song's menu, or by right-clicking the taskbar widget) gives a link for the service you pick in **Settings → Link type**: YouTube, YouTube Music, Spotify, Apple Music, Amazon Music, Tidal, Deezer, Pandora, SoundCloud or Audiomack. YouTube, YouTube Music, Apple Music and Deezer links go straight to the song; the others open a search for it on that service.
- **A Home page to scroll.** Home shows your playlists, your mixes, today's new songs, forgotten favourites, playlists for 16 genres (Pop, Hip-Hop, Rock, Metal, K-Pop and more, the biggest songs in each right now), then the top songs and albums.
- **Playlists and library.** Liked Songs, playlists and folders, with your own playlist pictures, plus listening history and mixes. New users start with a few example playlists.
- **Playlist converter.** Paste a public playlist link from Spotify, Apple Music, YouTube, Deezer, Tidal, Amazon Music, Pandora, SoundCloud or Audiomack, or paste a plain list of songs.
- **Synced lyrics.** Full-window now-playing screen with lyrics that scroll along with the song, and a blended full-bleed view.
- **Your own music.** Drop MP3, M4A, FLAC, WAV, OGG or Opus files into `Documents\Requiem Music`. They show up under **My Music**, and any playlist song you own plays from your file instead of streaming.
- **Discord Rich Presence.** Shows *Listening to Requiem* on your profile with the song, artist, album cover, a progress bar and a paused badge. Friends get a **Get song** button, and a **Join Jam** button while you're in a Jam.
- **Taskbar widget.** A small player on the Windows taskbar. Hover for controls, scroll to change the volume, right-click to move it or to copy a link to the song that's playing. It can optionally stay visible over full-screen games, while still hiding for full-screen videos in your browser or a video player.
- **Sound.** 6-band equalizer with presets, volume normalizing, volume levels and mono audio.
- **Look and feel.** White Mode, Dark Mode, Requiem, Sajé (soft sage and cream) and Gothic themes, custom colors, interface size, and tilting covers.
- **Auto-update.** Checks GitHub for new versions, downloads them in the background and shows an Update button.
- **Tray and startup.** Keeps playing from the tray when closed, can start with Windows (optionally hidden) and can stay always on top. Works with your keyboard's media keys.

### Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Play / pause |
| Left / Right | Seek 5 seconds |
| Ctrl + Left / Right | Previous / next song |
| M | Mute |
| Ctrl + F | Search |
| Alt + Left / Right | Back / forward |
| Esc | Leave the now-playing or blended view |

## Discord status

Discord status is on by default. It needs the **Discord desktop app** running on the same PC, because the browser version of Discord can't receive it. If Discord isn't open, Requiem waits quietly and connects as soon as you start Discord. Nothing breaks and no errors pop up.

You can turn it off, or check whether it's connected, in **Settings → Discord status**.

## Troubleshooting

**My Discord status doesn't show**
- Make sure the Discord desktop app is open, not Discord in a browser.
- In Discord, go to **Settings → Activity Privacy** and turn on **Share your detected activities with others**.
- Check **Settings → Discord status** in Requiem. It should say *Connected to Discord*.
- If you run Discord as administrator, run Requiem the same way, or neither as admin.

**Discord shows Requiem twice (also as "Playing" with a ? icon)**
Discord sometimes mistakes apps for games. In Discord, go to **User Settings → Registered Games** and remove Requiem from the list. The *Listening to Requiem* card stays.

**A song plays the wrong version or won't start.** Click **Wrong song? Try another version** under the song in the right-hand panel.

**An ad plays first.** Songs stream through YouTube, which sometimes plays an ad before them.

**"No internet connection" or searches fail.** Check your connection. If you searched a lot very quickly, wait a minute, because the music catalog limits how often you can search.

**The X button doesn't quit Requiem.** This is on purpose: the music keeps playing from the tray icon by the clock. To quit fully, right-click the tray icon and choose **Quit Requiem**, or turn off **Settings → Keep playing when closed**.

**The taskbar widget is missing.** It sits only in empty taskbar space, never over apps, the weather or the tray, so on a very full taskbar it may move or get narrower. It hides while a full-screen game or video is open, while an auto-hiding taskbar is tucked away, and when the taskbar is on the side of the screen. It works on Windows 10 and 11. Check **Settings → Taskbar widget**, or turn on **Show over full-screen games**.

**Updating.** Requiem updates itself. When a new version is ready, an **Update** button appears at the bottom of the sidebar, and **Settings → Updates** can check by hand. Press it and Requiem restarts on the new version, keeping your playlists and settings. The portable version can't replace itself, so its button opens the download page instead.

**Where's my data?** Playlists, likes and settings are stored in `%APPDATA%\Requiem`. Uninstalling keeps this folder, so delete it yourself if you want a clean start. The portable version uses the same folder.

**Uninstalling.** Go to **Windows Settings → Apps → Installed apps → Requiem → Uninstall**.

## Privacy

Requiem has no accounts, no tracking and no server of its own. Your library stays on your PC. It talks only to the services it plays and looks up music from: YouTube, Apple's iTunes Search, Deezer, LRCLIB, lyrics.ovh, the public playlist pages you paste, and the Discord app on your own computer.

## Licence

Copyright (c) 2026 Vyrzou. All rights reserved. Requiem is free to download and use, but it isn't open source: please don't copy, modify or redistribute it. See [LICENSE](LICENSE).
