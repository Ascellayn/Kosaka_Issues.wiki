![](https://github.com/Ascellayn/Kosaka_Issues/blob/main/Showcase/Random_Message.png?raw=true)

# Description
This set of functions aims to add functions that are silly and thus shouldn't be taken seriously. They are here to make Kosaka a more fun and less boring bot to use.
###### 🌲 Extended Modules → Fun

<br>

# Commands & More Details
## Coin
### `@User` `/coin` — Flips a coin and returns either Heads or Tails.  
###### Allowed Installs: ✔️ Guild Bot | ✔️ User Application
###### Allowed Places: ✔️ Guilds | ✔️ Kosaka DMs | ✔️ Private Channels



## Echo
### `@Hardware` `/echo (Message: str = "") (Reply: str = [Message ID]) (Silent: bool = False) (Attachment: File = None) (Spoiler: bool = False) (Delete After: int | None = None)` — Make Kosaka say anything you want.
###### Allowed Installs: ✔️ Guild Bot | ✖️ User Application
###### Allowed Places: ✔️ Guilds | ✖️ Kosaka DMs | ✖️ Private Channels



## Random Message
### `@User` `/random_message (Disable_Limit: bool = False) (Allow_Attachments_Only: bool = False)` — Display a completely random message from the currently active channel.
###### Allowed Installs: ✔️ Guild Bot | ✖️ User Application
###### Allowed Places: ✔️ Guilds | ✖️ Kosaka DMs | ✖️ Private Channels

*This command automatically uses cached results for an upward of 24 hours.*
###### Notice: This command is EXCRUCIATINGLY SLOW! Disabling the 4K Messages Limit will make the problem even worse!
**You can disable the Cache if you have Privacy Concerns using `/settings_guild`**, see [Guild Settings](https://github.com/Ascellayn/Kosaka_Issues/wiki/Settings#Guild) for more information.  

__How it works__: This command randomly picks a message based off the following:
- Does the message contain an attachment? (Unless Allow Attachements Only is False)
- Does the message contain a bad/silly word?



## Roll
### `@User` `/roll (Min: int = 0) (Max: int = 100)` — Randomly returns a number in-between (Min) and (Max) in a Terraria-styled message.
###### Allowed Installs: ✔️ Guild Bot | ✔️ User Application
###### Allowed Places: ✔️ Guilds | ✔️ Kosaka DMs | ✔️ Private Channels
*__Notice__: This command warns the roll was rigged if a custom value for (Min) or (Max) was specified.*