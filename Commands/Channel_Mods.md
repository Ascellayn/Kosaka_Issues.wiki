# Description
This set of functions adds "Flags" to channels which lets Kosaka perform certain actions or restricts certain users from sending specific things.
###### 🌲 Extended Modules → Channel_Mods
<br>

# Commands & More Details
## Media_Only
This module is in charge of automatically deleting messages in channels flagged with `Media Only` if a message does not contain any attachments nor links.

## Settings
All commands in this module follow the following authorization table:
###### Allowed Installs: ✔️ Guild Bot | ✖️ User Application
###### Allowed Places: ✔️ Guilds | ✖️ Kosaka DMs | ✖️ Private Channels

### `@Root` `/channel_mods media_only` — Toggles the channel to be Media-Only or not.  
### `@Root` `/channel_mods kosaka_announcements` — Toggles the channel to allow Kosaka to post Announcements.
### `@Root` `/channel_mods welcome_channel` — Toggles the channel to announce the Arrival and Departure of Server Members (see [Welcomer](https://github.com/Ascellayn/TSN_Kosaka-Issues/wiki/Charm#welcomer) module)