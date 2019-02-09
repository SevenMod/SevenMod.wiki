Adds basic admin commands.

## Admin Commands

| Command           | Arguments (_\<required\> [optional]_) | Access  | Description                                             |
| ----------------- | ------------------------------------- | ------- | ------------------------------------------------------- |
| `sm cancelvote`   |                                       | Vote    | Cancels a vote in progress                              |
| `sm cvar`         | \<cvar\> \<value\>                    | Convars | Changes a SevenMod console variable                     |
| `sm kick`         | \<target\> [reason]                   | Kick    | Kicks a player from the server                          |
| `sm rcon`         | \<command\>                           | RCON    | Executes a command on the server console                |
| `sm reloadadmins` |                                       | Ban     | Reloads the admin list                                  |
| `sm resetcvar`    | \<cvar\>                              | Convars | Resets a SevenMod console variable to its default value |
| `sm who`          |                                       | Generic | Lists connected clients and their access flags          |
