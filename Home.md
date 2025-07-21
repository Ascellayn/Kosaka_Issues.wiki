# This wiki is really incomplete
The barebones informations should be there but things are of course subject to change.

<br>

## [Click here for instructions on how to get Kosaka](https://github.com/Ascellayn/TSN_Kosaka-Issues/wiki/Getting-Kosaka)

<br>

### Kosaka v2.4.0 Breaking Changes Notice
The next major update of Kosaka, version v2.4.0, contains a **massive rewrite** to many commonly used core functions. The following Data ***will be reset*** upon release:
- Archival Data (ALL message history will be lost, make sure to run `/archive dump` before the update, we will warn when v2.4.0 comes out)
- User History Data
- `/random_message` Cache
- Channels tagged with `Welcome_Channel` will no longer have this tag as we're separating the Welcoming and Departure messages.

Permissions and Channel_Mods are also affected, but I will manually fix those to prevent perturbations.