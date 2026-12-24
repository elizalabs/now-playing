# now-playing

A Windows utility written in Rust to be blazingly fast, simple, and easy to use. It gets the currently playing media using WinRT and displays its attributes. It also exposes commands to control the playback.

## Using with Firebot

now-playing can be used with [Firebot](https://firebot.app/) to share your currently playing media with your Stream on Twitch!

1. Download [now-playing.exe](https://github.com/elizalabs/now-playing/releases/latest/download/now-playing.exe)
1. Place `now-playing.exe` in `%APPDATA%\Firebot\v5\overlay-resources`
1. Download one of the Firebot setup files
   - [`!nowplayingtidal` command](https://github.com/elizalabs/now-playing/releases/latest/download/!nowplayingtidal%20command.firebotsetup) (alias: `!song`) gets the current media from Tidal
   - [`!nowplayingmediaplayer` command](https://github.com/elizalabs/now-playing/releases/latest/download/!nowplayingmediaplayer%20command.firebotsetup) (alias: `!song`) gets the current media from Media Player
   - [`!nowplayingspotify` command](https://github.com/elizalabs/now-playing/releases/latest/download/!nowplayingspotify%20command.firebotsetup) (alias: `!song`) gets the current media from Spotify
   - [`!nowplaying` command](https://github.com/elizalabs/now-playing/releases/latest/download/!nowplaying%20command.firebotsetup) (alias: `!song`) gets the current media from the media player Windows thinks is currently playing. It is recommended that you use one of the other setups, unless you use a different media player or frequently switch media players
1. In Firebot, import the setup file by going to File->Firebot Setups->Import Firebot Setup...
1. Play something in the media player matching the setup file you downloaded
1. Send `!song` in your chat (this is an alias on all of the Firebot setup files)
   - If this doesn't work, ensure that you have no other commands that use `!song` as the command or alias

> [!NOTE]
> If you modify one of these commands and re-import the corresponding Firebot setup file, your changes may be overwritten.
