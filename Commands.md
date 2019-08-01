> Auto generated command manual | Thu, 01 Aug 2019 14:48:02 UTC

# Command List

## CHAT
- [say](#say)
- [quote](#quote)
- [vote](#vote)
- [twitch](#twitch)
- [ghost](#ghost)
- [exec](#exec)
- [tag](#tag)

## ETC
- [user](#user)
- [id](#id)
- [bug](#bug)
- [stats](#stats)
- [test](#test)

## GENERAL
- [help](#help)
- [info](#info)
- [ment](#ment)

## GLOBAL ADMIN
- [game](#game)

## GUILD ADMIN
- [backup](#backup)

## GUILD CONFIG
- [prefix](#prefix)
- [perms](#perms)
- [autorole](#autorole)
- [modlog](#modlog)
- [voicelog](#voicelog)
- [joinmsg](#joinmsg)
- [leavemsg](#leavemsg)

## MODERATION
- [clear](#clear)
- [mvall](#mvall)
- [report](#report)
- [kick](#kick)
- [ban](#ban)
- [mute](#mute)
- [notify](#notify)
- [inv](#inv)

# Command Details

## CHAT

### say

> send an embeded message with the bot

| | |
|---|---|
| Permission | 3 |
| Group | CHAT |
| Aliases | msg |

**Usage**  
`say [flags] <message>`  
  
**Flags:**   
```  
-c string  
	color (default "orange")  
-f string  
	footer  
-raw string  
	raw embed from json (see https://discordapp.com/developers/docs/resources/channel#embed-object)  
-t string  
	title  
```  
**Colors:**  
pink, orange, white, cyan, green, yellow, black, red, violet, blue

### quote

> quote a message from any chat

| | |
|---|---|
| Permission | 0 |
| Group | CHAT |
| Aliases | q |

**Usage**  
`quote <msgID/msgURL>`

### vote

> create and manage polls

| | |
|---|---|
| Permission | 0 |
| Group | CHAT |
| Aliases | poll |

**Usage**  
`vote <description> | <possibility1> | <possibility2> (| <possibility3> ...)` - create vote  
`vote list` - display currentltly running votes  
`vote expire <duration> (<voteID>)` - set expire to last created (or specified) vote  
`vote close (<VoteID>|all)` - close your last vote, a vote by ID or all your open votes

### twitch

> Get notifications in channels when someone goes live on twitch

| | |
|---|---|
| Permission | 5 |
| Group | CHAT |
| Aliases | tn, twitchnotify |

**Usage**  
`twitch` - list all currently monitored twitch channels  
`twitch <twitchUsername>` - get notified in the current channel when the streamer goes online  
`twitch remove <twitchUsername>` - remove monitor

### ghost

> Send a message when someone ghost pinged a member

| | |
|---|---|
| Permission | 3 |
| Group | CHAT |
| Aliases | gp, ghostping, gping |

**Usage**  
`ghost` - display current ghost ping settings  
`ghost set (<msgPattern>)` - Set a ghost ping message pattern. If no 2nd argument is provided, the default pattern will be used.  
`ghost reset` - reset message and disable ghost ping warnings  
  
Usable variables in message pattern:  
- `{@pinger}` - mention of the user sent the ghost ping  
- `{pinger}` - username#discriminator of the user sent the ghost ping  
- `{@pinged}` - mention of the user got ghost pinged  
- `{pinged}` - username#discriminator of the user got ghost pinged  
- `{msg}` - the content of the message which ghost pinged  
  
Default message pattern:  
```  
{pinger} ghost pinged {pinged} with message:  
  
{msg}  
```

### exec

> setup code execution of code embeds

| | |
|---|---|
| Permission | 5 |
| Group | CHAT |
| Aliases | ex, execute, jdoodle |

**Usage**  
`exec setup` - enter jdoodle setup  
`exec reset` - disable and delete token from database  


### tag

> set texts as tags which can be fastly re-posted later

| | |
|---|---|
| Permission | 0 |
| Group | CHAT |
| Aliases | t, note |

**Usage**  
`tag` - Display all created tags on the current guild  
`tag create <identifier> <content>` - Create a tag  
`tag edit <identifier|ID> <content>` - Edit a tag  
`tag delete <identifier|ID>` - Delete a tag  
`tag raw <identifier|ID>` - Display tags content as raw markdown  
`tag <identifier|ID>` - Display tag

## ETC

### user

> Get information about a user

| | |
|---|---|
| Permission | 0 |
| Group | ETC |
| Aliases | u, profile |

**Usage**  
`profile (<userResolvable>)` - get user info

### id

> Get the discord ID(s) by resolvable

| | |
|---|---|
| Permission | 0 |
| Group | ETC |
| Aliases | ids |

**Usage**  
`id (<resolvable>)`

### bug

> Get information how to submit a bug report or feature request

| | |
|---|---|
| Permission | 0 |
| Group | ETC |
| Aliases | bugreport, issue, suggestion |

**Usage**  
`bug`

### stats

> display some stats like uptime or guilds/user count

| | |
|---|---|
| Permission | 0 |
| Group | ETC |
| Aliases | uptime, numbers |

**Usage**  
`stats`

### test

> just for testing purposes

| | |
|---|---|
| Permission | 999 |
| Group | ETC |
| Aliases |  |

**Usage**  


## GENERAL

### help

> display list of command or get help for a specific command

| | |
|---|---|
| Permission | 0 |
| Group | GENERAL |
| Aliases | h, ?, man |

**Usage**  
`help` - display command list  
`help <command>` - display help of specific command

### info

> display some information about this bot

| | |
|---|---|
| Permission | 0 |
| Group | GENERAL |
| Aliases | information, description, credits, version, invite |

**Usage**  
`info`

### ment

> toggle the mentionability of a role

| | |
|---|---|
| Permission | 4 |
| Group | GENERAL |
| Aliases | mnt, mention, mentions |

**Usage**  
`ment` - display currently mentionable roles  
`ment <roleResolvable> (g)` - make role mentioanble until you mention the role in a message on the guild. By attaching the parameter `g`, the role will be mentionable until this command will be exeuted on the role again.

## GLOBAL ADMIN

### game

> set the presence of the bot

| | |
|---|---|
| Permission | 999 |
| Group | GLOBAL ADMIN |
| Aliases | presence, botmsg |

**Usage**  
`game msg <displayMessage>` - set the presence game text  
`game status <online|dnd|idle>` - set the status

## GUILD ADMIN

### backup

> enable, disable and manage guild backups

| | |
|---|---|
| Permission | 9 |
| Group | GUILD ADMIN |
| Aliases | backups, bckp, guildbackup |

**Usage**  
`backup <enable|disable>` - enable or disable backups for your guild  
`backup (list)` - list all saved backups  
`backup restore <id>` - restore a backup

## GUILD CONFIG

### prefix

> set a custom prefix for your guild

| | |
|---|---|
| Permission | 10 |
| Group | GUILD CONFIG |
| Aliases | pre, guildpre, guildprefix |

**Usage**  
`prefix` - display current guilds prefix  
`prefix <newPrefix>` - set the current guilds prefix

### perms

> Set the permission for specific groups on your server

| | |
|---|---|
| Permission | 10 |
| Group | GUILD CONFIG |
| Aliases | perm, permlvl, plvl |

**Usage**  
`perms` - get current permission settings  
`perms <LvL> <RoleResolvable> (<RoleResolvable> ...)` - set permission level for specific roles

### autorole

> set the autorole for the current guild

| | |
|---|---|
| Permission | 9 |
| Group | GUILD CONFIG |
| Aliases | arole |

**Usage**  
`autorole` - display currently set autorole  
`autorole <roleResolvable>` - set an auto role for the current guild  
`autorole reset` - disable autorole

### modlog

> set the mod log channel for a guild

| | |
|---|---|
| Permission | 6 |
| Group | GUILD CONFIG |
| Aliases | setmodlog, modlogchan, ml |

**Usage**  
`modlog` - set this channel as modlog channel  
`modlog <chanResolvable>` - set any text channel as mod log channel  
`modlog reset` - reset mod log channel

### voicelog

> set the mod log channel for a guild

| | |
|---|---|
| Permission | 6 |
| Group | GUILD CONFIG |
| Aliases | setvoicelog, voicelogchan, vl |

**Usage**  
`voicelog` - set this channel as voicelog channel  
`voicelog <chanResolvable>` - set any text channel as voicelog channel  
`voicelog reset` - reset voice log channel

### joinmsg

> Set a message which will be sent into the defined channel when a member joins.

| | |
|---|---|
| Permission | 4 |
| Group | GUILD CONFIG |
| Aliases | joinmessage |

**Usage**  
`joinmsg msg <message>` - Set the message of the join message.`joinmsg channel <ChannelIdentifier>` - Set the channel where the message will be sent into.  
`joinmsg reset` - Reset and disable join messages.  
  
`[user]` will be replaced with the user name and `[ment]` will be replaced with the users mention when used in message text.

### leavemsg

> Set a message which will be sent into the defined channel when a member leaves.

| | |
|---|---|
| Permission | 4 |
| Group | GUILD CONFIG |
| Aliases | leavemessage |

**Usage**  
`leavemsg msg <message>` - Set the message of the leave message.`leavemsg channel <ChannelIdentifier>` - Set the channel where the message will be sent into.  
`leavemsg reset` - Reset and disable leave messages.  
  
`[user]` will be replaced with the user name and `[ment]` will be replaced with the users mention when used in message text.

## MODERATION

### clear

> clear messages in a channel

| | |
|---|---|
| Permission | 8 |
| Group | MODERATION |
| Aliases | c, purge |

**Usage**  
`clear` - delete last message  
`clear <n>` - clear an ammount of messages  
`clear <n> <userResolvable>` - clear an ammount of messages by a specific user

### mvall

> move all members in your current voice channel into another one

| | |
|---|---|
| Permission | 4 |
| Group | MODERATION |
| Aliases | mva |

**Usage**  
`mvall <otherChanResolvable>`

### report

> report a user

| | |
|---|---|
| Permission | 5 |
| Group | MODERATION |
| Aliases | rep, warn |

**Usage**  
`report <userResolvable>` - list all reports of a user  
`report <userResolvable> [<type>] <reason>` - report a user *(if type is empty, its defaultly 0 = warn)*  
`report revoke <caseID> <reason>` - revoke a report  
  
**TYPES:**  
`0` - KICK  
`1` - BAN  
`2` - MUTE  
`3` - WARN  
`4` - AD  
Types `BAN`, `KICK` and `MUTE` are reserved for bands and kicks executed with this bot.

### kick

> kick users with creating a report entry

| | |
|---|---|
| Permission | 6 |
| Group | MODERATION |
| Aliases | userkick |

**Usage**  
`kick <UserResolvable> <Reason>`

### ban

> ban users with creating a report entry

| | |
|---|---|
| Permission | 8 |
| Group | MODERATION |
| Aliases | userban |

**Usage**  
`ban <UserResolvable> <Reason>`

### mute

> Mute members in text channels

| | |
|---|---|
| Permission | 4 |
| Group | MODERATION |
| Aliases | m, silence |

**Usage**  
`mute setup (<roleResolvable>)` - creates (or uses given) mute role and sets this role in every channel as muted  
`mute <userResolvable>` - mute/unmute a user  
`mute list` - display muted users on this guild  
`mute` - display currently set mute role

### notify

> get, remove or setup the notify rule

| | |
|---|---|
| Permission | 0 |
| Group | MODERATION |
| Aliases | n |

**Usage**  
`notify setup (<roleName>)` - creates the notify role and registers it for this command  
`notify` - get or remove the role

### inv

> manage Discord invite blocking in chat

| | |
|---|---|
| Permission | 6 |
| Group | MODERATION |
| Aliases | invblock |

**Usage**  
`inv enable <permLvL>` - enable invite link blocking for members with permission level below passed level  
`inv disable` - disable link blocking

