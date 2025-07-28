![](https://github.com/Ascellayn/Kosaka_Issues/blob/main/Showcase/Manual_Images/Manual_ChannelMods.gif?raw=true)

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
### `@Root` `/channel_mods welcome_channel` — Toggles the channel to announce the Arrival of Server Members (see [Welcomer](https://github.com/Ascellayn/Kosaka_Issues/wiki/Charm#welcomer) module).
### `@Root` `/channel_mods departure_channel` — Toggles the channel to announce the Departure of Server Members (see [Welcomer](https://github.com/Ascellayn/Kosaka_Issues/wiki/Charm#welcomer) module).
### `@Root` `/channel_mods sanction_logs` — Toggles the channel to announce punishments given by moderators.
*↑ [!] THIS CURRENTLY DOES NOTHING, Will probably do in v2.5.0 [!] ↑*  
In the interest of getting Kosaka v2.4.0 out as fast as possible (due to how horribly delayed it was), this Channel Flag currently does not do anything.  

### `@Root` `/channel_mods list_channels` — Displays the flags set for all channels in the server.
### `@User` `/channel_mods info` — Displays the flags set for this channel.