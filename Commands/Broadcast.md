# Description
The Sirio Network Administrator reserved module in which a TSN Admin can send a message to all channels flagged with `Kosaka Announcements` (see [Channel Mods](https://github.com/Ascellayn/Kosaka_Issues/wiki/Channel_Mods)).  
Broadcasts are urgent / important messages related to Kosaka that are by default sent to every Server Owner that Kosaka can reach while also sending the messages in channels flagged with `Kosaka Announcements`. This behavior of sending messages in Direct Messages can be disabled by modifying your [Kosaka User Settings](https://github.com/Ascellayn/Kosaka_Issues/wiki/Settings#user).  
*We however do not recommend disabling receiving broadcasts*.
###### 🌲 Core Modules → Non-Essential

<br>

# Commands & More Details
### `@Hardware` `/broadcast (Title: str) (Description: str)` — Send an embed message to every channel flagged with `Kosaka Announcements` and all Server Owners that have enabled the feature.
- `Title` | String representing the title of the Embed.
- `Description` | String representing the Description of the Embed.
###### Allowed Installs: ✔️ Guild Bot | ✔️ User Application  
###### Allowed Places: ✖️ Guilds | ✔️ Kosaka DMs | ✖️ Private Channels