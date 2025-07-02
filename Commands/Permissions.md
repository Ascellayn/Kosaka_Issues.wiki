# Description
This mono-module handles the manipulation or viewing of user's permission levels. Kosaka has an entirely separate permission system for security reasons and to permit more stealthy administrative moves.
###### 🌲 Core Modules
<br>

# Commands & More Details
All commands in this module follow the following authorization table:
###### Allowed Installs: ✔️ Guild Bot | ✖️ User Application
###### Allowed Places: ✔️ Guilds | ✖️ Kosaka DMs | ✖️ Private Channels

**(Power)**:
##### - `Hardware` *(Un-selectable)* | The Sirio Network Administrator, access to commands tied to Kosaka's Development.
##### - `Server Owner` *(Un-selectable)* | Absolute administrative powers, targeted at... the server's owners. (wow)
###### - `Kernel` | Near-Absolute administrative powers, targeted at trusted Administrators.
###### - `Root` | Regular administrative powers, targeted at Moderators.
###### - `Privileged` | Additional safe commands, targeted at VIPs.
###### - `User` | Basic Command access.

### `@Kernel` `/permissions set (User) (Power)` — Changes the permission of `(User)` to `(Power)`.
*__Notice__: Hardware-Level Users or Kosaka cannot be modified.*

### `@Privileged` `/permissions info (User)` — Returns the Power Level of a specified `(User)`.

### `@Server Owner` `/permissions privilege_escalation` — Grants the Server Owner Kernel-Level permissions.