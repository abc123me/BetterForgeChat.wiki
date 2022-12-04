Welcome to the BetterForgeChat wiki!

# Configuration
BetterForgeChat uses standard Forge configuration files found in your `config/` directory as `config/bfcmod-common.toml`, these files can be edited by VIM or whatever Windows plebs use (I use Arch btw). The default configuration file is shown below:
```toml
[BetterForgeChatModConfig]
	#  Controls the chat message format
	#    $prefix is replaced by the user's prefix or nothing if the user has no prefix
	#    $suffix is replaced by the user's suffix or nothing if the user has no suffix
	#    $name is replaced by the user's name, or nickname if they have one
	playerNameFormat = "$prefix$name$suffix"
	#  Controls the chat message format
	#    $time is replaced by the timestamp field or nothing if disabled
	#    $name is replaced by the user's name, or nickname if they have one
	#    $msg is replaced by the username's message (if you use it more then once it WILL break this mod)
	chatMessageFormat = "$time | $name: $msg"
	#  Timestamp format following the java SimpleDateFormat
	#    Read more here: https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html
	timestampFormat = "HH:mm"
	#  Enables or disables the filling in of timestamps
	enableTimestamp = true
	#  Enables or disables FTB essentials nickname integration
	useFtbEssentials = true
	#  Enables or disables LuckPerms integration
	useLuckPerms = true
	#  Permission name required to use color chat (automatically starts with "bfcmod.")
	#    You probably shouldn't change this unless you really need to
	coloredChatPermission = "chat.colors"
	#  Permission name required to use styles in chat (automatically starts with "bfcmod.")
	#    You probably shouldn't change this unless you really need to
	styledChatPermission = "chat.styles"
	#  Enables or disables custom tab list information
	tabList = true
	#  Enables or disables prefixes&suffixes in the tab list
	tabListMetadata = true
	#  Enables or disables nicknames in the tab list
	tabListNicknames = false
```
The server must be restarted for any changes made in this file to take effect


# Permissions
## How they work?
BetterForgeChat uses the Forge PermissionAPI to register and handle permissions with any off-the-shelf permission manager. We recommend the use of LuckPerms since it was used during the development of BetterForgeChat however FTBRanks and other similar permissions managers should work just fine as long as they use the Forge PermissionAPI

Permissions can be given or removed from a player to enable and disable features of BetterForgeChat, for instance if colors and styled chat should only be reserved for server administrators you can use your permission manager to disable colors and styles for regular players:
```
/lp group default permission set bfcmod.chat.colors false
/lp group default permission set bfcmod.chat.styles false
/lp group admin permission set bfcmod.chat.colors true
/lp group admin permission set bfcmod.chat.styles true
```

## Available permissions
BetterForgeChat has the following available permissions:
```
- bfcmod.chat.colors (Defaults to true, when false the player cannot use colors in chat)
- bfcmod.chat.styles (Defaults to true, when false the player cannot use styles in chat)
```