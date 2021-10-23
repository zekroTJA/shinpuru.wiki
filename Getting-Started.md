# Getting Started

This step-by-step guide will lead you through the steps after inviting shinpuru to your guild.

> All these steps can also be done in the **web interface**:
> - Stable: https://shnp.de 
> - Canary: https://c.shnp.de 

<br/>

1. Set the permissions for your roles using the [**`perms`**](https://github.com/zekroTJA/shinpuru/wiki/Commands#perms)`command:  
*example*: `sp!perms +sp.guild.mod.*` Moderators Admins`  
[**Here**](https://github.com/zekroTJA/shinpuru/wiki/Permissions-Guide) you can read about how the permission system works and [**here**](https://github.com/zekroTJA/shinpuru/wiki/Commands) you can find a list of all commands with their permission domains.

1. Set the servers autorole with the [**`autorole`**](https://github.com/zekroTJA/shinpuru/wiki/Commands#autorole) command. This role will be automatically assigned to every new member joined guild.  
*example:* `sp!autorole Member`

1. Set a mod log channel with the [**`modlog`**](https://github.com/zekroTJA/shinpuru/wiki/Commands#modlog) command. If you report, kick, mute or ban someone, this will be documented in the mod log channel. Just execute this command in the channel to set it as mod log channel or specify a specific channel by resolvable:  
*example:* `sp!modlog #modlog`

1. Set a voice log channel with the [**`voicelog`**](https://github.com/zekroTJA/shinpuru/wiki/Commands#voicelog) command. If someone joines, leaves or moves between voice channels, this will be displayed in the voice log channel. Just execute this command in the channel to set it as voice log channel or specify a specific channel by resolvable:  
*example:* `sp!voicelog #voicelog`