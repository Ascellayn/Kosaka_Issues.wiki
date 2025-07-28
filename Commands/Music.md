![](https://github.com/Ascellayn/Kosaka_Issues/blob/main/Showcase/Manual_Images/Manual_Music.gif?raw=true)

# Description
This mono-module takes advantage of the [Kosaka Music Downloading Service](https://github.com/Ascellayn/Kosaka_MDS) to download and play songs from **YouTube, Soundcloud or Bandcamp**.  
As KMDS is not directly tied to Kosaka, support for additional websites is handled on the KMDS side and must be requested there.  
###### 🌲 Extended Modules → Voice → Music

<br>

# Commands & More Details
All commands in this module follow the following authorization table:
###### Allowed Installs: ✔️ Guild Bot | ✖️ User Application
###### Allowed Places: ✔️ Guilds | ✖️ Kosaka DMs | ✖️ Private Channels


### `@User` `/music add (URL)` — Queue n' play a specified song!  

### `@Root` `/music stop` — Stops and clears the Music playlist in the Server. Also disconnects Kosaka as a result from the voice channel she's currently in.  
### `@Privileged` `/music restart` — Restarts the song, playing it from the very beginning again.  
### `@Privileged / Song Requester` `/music skip` — Skips the currently playing song.  
### `@Privileged` `/music loop` — Toggle whenever the current song should loop or not.  
### `@User` `/music queue` — See all the songs that are currently playing and queued in the server!  

## Music Player
When a song is currently playing, a special "Playback" Embed is displaying with a few buttons.
- `[⏹️]` | Effectively runs `/music stop`
- `[️⏮️]` | Effectively runs `/music restart`
- `[⏭️]` | Effectively runs `/music skip`
- `[🔁]` | Effectively runs `/music loop`
- `[📋]` | Effectively runs `/music queue`