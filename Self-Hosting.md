# Getting the Binaries

You have two options to get the shinpuru bot binaries:

1. **Downlaod the procompiled binaries**  
Go to [**releases**](https://github.com/zekroTJA/shinpuru/releases) and download the procompiled binaries for your system.

2. **Self-compiling**
For this options, read the [**wiki page**](https://github.com/zekroTJA/shinpuru/wiki/Self-Compiling) about self compiling shinpuru.

# Config Setup

1. Place the binary in an empty directory.

2. Start the binary. This will generate a new config file with the name `config.yaml`.  If you want to chose an other location or name of the config, start the bot with the flag `-c` followed by the name and location of the config file.
```
# for eyample:
$ ./shinpuru -c myConfig.yaml
```
> **Attention:** If you enter an non-existing path, shinpuru will not create the path to the file and will exit with a panic.

3. Open the generated config file and enter your values:
- `configVersionPleaseDoNotChange`  
  Like the name says, this is a value to verify the version in which the config file was created 
  and will tell shinpuru if your config structure is outdated. So, please do not touch this value. ;)
- `discord`
  - `token`  
    Enter the API token of your bot, which you will get [here](https://discordapp.com/developers/applications).
  - `generalprefix`  
    This is the stadard prefix which will be accessable on all guilds beside the guilds specific prefixes. 
    Defaultly, this value is `sp!`.
  - `onwnerid`  
    This is your Discord account ID. 
    [Here](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) 
    you can read hwo to get your account's ID.
- `database`
  - `type`  
    Here you can choose the database type you want to use. Currently, only `mysql` and `sqlite` are available.
  - `mysql`
    - `host`  
      The host adress of your MySql database. This can be an IP address, a DNS name or localhost.
    - `user`  
      The username of the account used to access the database. Is is recommendet to create an extra account for the bot
      with the username `shinpuru`.
    - `password`  
      The password of the used database account.
    - `database`  
      The name of the database. It is recommendet to nam the database like the user `shinpuru`.
  - `sqlite`
    - `dbfile`  
      The name and location of the sqlite database file. Defaultly, it is `shinpuru.sqlite3.db`.
- `commandlogging`  
  Enable or disable if the entered commands should be logged in stdout.
- `permissions`
  - `customcmdpermissions`  
    Here you can set custom permission levels for each command by it's main prefix lie in following example:  
    `clear: 5`
  - `botownerlevel`  
    This is the permission level the bot owner (probably you) will automatically have on all guilds.
  - `guildownerlevel`  
    This is the permission level the guild owners will have on their own guilds.

> [**Here**](https://github.com/zekroTJA/shinpuru/blob/master/config.example.yaml) you can find an example config file.

3. Now, you can restart the bot like in step 2. You can use something like [**screen**](https://www.rackaid.com/blog/linux-screen-tutorial-and-how-to) or [**pm2**](https://github.com/Unitech/pm2) to run the bot as deamon.