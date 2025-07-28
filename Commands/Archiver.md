![](https://github.com/Ascellayn/Kosaka_Issues/blob/main/Showcase/Manual_Images/Manual_Archiver.gif?raw=true)

# Description
This set of modules are what constitutes Kosaka's extremely powerful archival system (alias in less fancy terms, its Message Logger).  
**It is by default enabled and is an opt-out feature if you are worried about privacy.**
###### 🌲 Extended Modules → Archiver

<br>

# Commands & More Details
## Manager
All commands in this module follow the following authorization table:
###### Allowed Installs: ✔️ Guild Bot | ✖️ User Application
###### Allowed Places: ✔️ Guilds | ✖️ Kosaka DMs | ✖️ Private Channels


**[Event Type]**:
###### - `All` | Every single Event Archived.
###### - `Message` | Every single Message-Type Events archived.
###### - `Snipe` | Every single Message-Type Events archived that have either been deleted or edited.
###### - `Normal` | Only Message-Type Events archived that have never been deleted or edited.
###### - `Edited` | Only Message-Type Events archived that have been edited.
###### - `Deleted` | Only Message-Type Events archived that have been deleted.
###### - `System` | Only System-Type Events such as interactions that have been archived.


### `@Kernel` `/archiver dump (Event_Type: [Event Type] = All)` — Uploads the JSON File containing all Events archived by Kosaka and filtered by (Event Type).  

*__Quirk__: The uploaded JSON is not identical to what is stored on TSN's Servers: it is normally Compressed and events are stored from Oldest Event to Newest.*  
### `@Root` `/archiver view (Event_Type: [Event Type] = Snipe)` — Initializes an interactive view which lets you visualize Archived Events.
- `[⏮️]` | Advance 1 Event in the Future.
- `[⏭️]` | Advance 1 Event in the Past.
- `[⬆️]` | Advance 1 Event History in the Future.
- `[⬇️]` | Advance 1 Event History in the Past.
- `[👁️]` | Displays the Event publicly.


### `@Kernel` `/archiver delete` — Wipes entirely the archive for the current channel.  
### `@Kernel` `/archiver nuke` — Wipes entirely the archive for ALL channels inside the server.  
*__Note__: We recommend running this command AFTER disabling the Archiver, otherwise archives of the commands executed to disable the Archiver will remain.*  


## Loggers
This module is in charge of automatically writing Events to the Archive.  
__The following Events are recorded__:
- Executed Slash Commands
- New / Edited / Deleted Message
- New / Leaving / Banned / Updated Members
- Reactions (History not recorded)
- Followed Channels System Messages
Message Archives are stored under `Data/Archive/Messages/[Guild_ID]/[Channel_ID].cjson` while User Archives at `Data/Archive/Users/[Guild_ID]/[User_ID].cjson` as a 7z Compressed JSON file.  
**You can disable the Archiver if you have Privacy Concerns using `/settings_guild` (and `/settings_user` for profile history)**  
*Please note disabling the Archiver will not stop Kosaka from archiving the profile history of server members, each individual member must manually exclude themselves from their user profile from being archived. see [User Settings](https://github.com/Ascellayn/Kosaka_Issues/wiki/Settings#user) for more information*