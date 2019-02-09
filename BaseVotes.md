Adds basic voting commands.

## Configuration

File: **BaseVotes.xml**

| Property          | Default | Description                                                             |
| ----------------- | ------- | ----------------------------------------------------------------------- |
| `VoteBanPercent`  | `0.60`  | The percentage of players that must vote yes for a successful ban vote  |
| `VoteKickPercent` | `0.60`  | The percentage of players that must vote yes for a successful kick vote |

## Admin Commands

| Command       | Arguments (_\<required\> [optional]_) | Access | Description                                               |
| ------------- | ------------------------------------- | ------ | --------------------------------------------------------- |
| `sm vote`     | \<question\> [options] ...            | Vote   | Starts a vote                                             |
| `sm voteban`  | \<target\>                            | Vote   | Starts a vote to temporarily ban a player from the server |
| `sm votekick` | \<target\>                            | Vote   | Starts a vote to kick a player from the server            |
