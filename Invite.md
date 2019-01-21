Here you can choose between the stable or canary version of shinpuru:

<a href="https://discordapp.com/api/oauth2/authorize?client_id=524847123875889153&scope=bot&permissions=2080894065"><img src="https://img.shields.io/badge/%20-INVITE%20STABLE-0288D1.svg?style=for-the-badge&logo=discord" height="30" /></a>

<a href="https://discordapp.com/api/oauth2/authorize?client_id=536916384026722314&scope=bot&permissions=2080894065"><img src="https://img.shields.io/badge/%20-INVITE%20CANARY-FFA726.svg?style=for-the-badge&logo=discord" height="30" /></a>

> **Attention**<br>The canary version runs on the latest build pushed to the dev branch and can contain bugs! Also the canary version is running on a seperate database which is not included in my daily database backup.

# Guild Configuration

1. Set your guild's prefix for shinpuru by using the [**`prefix`**](https://github.com/zekroTJA/shinpuru/wiki/Commands#prefix) command:  
*example:* `sp!prefix !`

2. Set the permission levels for specific roles with the [**`perms`**](https://github.com/zekroTJA/shinpuru/wiki/Commands#perms) command:  
*example:* `sp!perms 5 Moderators`  
> If you need a list of all commands permission levels, just enter the [`help`](https://github.com/zekroTJA/shinpuru/wiki/Commands#help) command. There, you will see numbers behind the command descriptions, which are the commands required permission levels.

3. Set the servers autorole with the [**`autorole`**](https://github.com/zekroTJA/shinpuru/wiki/Commands#autorole) command. This role will be automatically assigned to every new member joined guild.  
*example:* `sp!autorole Member`

4. Set a mod log channel with the [**`modlog`**](https://github.com/zekroTJA/shinpuru/wiki/Commands#modlog) command. If you report, kick, mute or ban someone, this will be documented in the mod log channel. Just execute this command in the channel to set it as mod log channel or specify a specific channel by resolvable:  
*example:* `sp!modlog #modlog`

5. Set a voice log channel with the [**`voicelog`**](https://github.com/zekroTJA/shinpuru/wiki/Commands#voicelog) command. If someone joines, leaves or moves between voice channels, this will be displayed in the voice log channel. Just execute this command in the channel to set it as voice log channel or specify a specific channel by resolvable:  
*example:* `sp!voicelog #voicelog`