Adds basic admin chat commands.

## Configuration

File: **BaseChat.xml**

| Property   | Default | Description                                  |
| ---------- | ------- | -------------------------------------------- |
| `ChatMode` | `True`  | Allow players to send messages to admin chat |

## Admin Commands

| Command   | Arguments (_\<required\> [optional]_) | Access | Description                             |
| --------- | ------------------------------------- | ------ | --------------------------------------- |
| `sm say`  | [color] \<message\>                   | Chat   | Sends a message to all players          |
| `sm psay` | \<target\> \<message\>                | Chat   | Sends a message privately to one player |
| `sm chat` | \<message\>                           | Chat   | Sends a message to all admins           |
