# Permissions

## Toolkit

| Command                          | Permission Node | Example                                                               | Description                                                        |
|----------------------------------|-----------------|-----------------------------------------------------------------------|--------------------------------------------------------------------|
| /forcetp <player> | `tk.forcetp` | /forcetp Stale_Muffins | Teleport to a player regardless of whether they are in /v. |
| /checkop <player> |  `tk.checkop` | /checkop Stale_Muffins | Checks whether a player is op. |
| /getgamemode <player> | `tk.getgm` | /getgamemode Stale_Muffins | Displays a user's current gamemode. |
| /totalnick <nickname>            | `tk.totalnick`    | /totalnick nickname                                                   | Gives the player a nickname without it  being preceded by a tilde. |
| /reallist                        | `tk.reallist`     | /reallist                                                             | Displays a list of all players, including those in using /v.       |
| /forcemsg <player> <message>     | `tk.forcemsg`     | /forcemsg Stale_Muffins Even though you're in /v,  I can message you. | Allows the player to message a player, including those in /v.      |
| /toolkit                         | `tk.toolkit`      | /toolkit                                                              | Displays the Toolkit help dialogue.                                |
| /checkperm <player> <permission> | `tk.checkperm`    | /checkperm Stale_Muffins tk.checkperm                                 | Checks if a player is allowed a certain permission.                |
| /getflyers                       | `tk.getflyers`    | /getflyers                                                            | Displays a list of all players who are flying.                     |
| /getcoords <player>              | `tk.getcoords`    | /getcoords Stale_Muffins                                              | Displays the current coordinate location of a player.              |
| /getworld <player>               | `tk.getworld`     | /getworld Stale_Muffins   | Displays a user's current world.                                             |                                                                    |

##CleanChat

| Command                   | Permission Node   | Example                                        | Description                                                               |
|---------------------------|-------------------|------------------------------------------------|---------------------------------------------------------------------------|
| /cleanchat                | `N/A`               | /cleanchat                                     | Displays the current CleanChat version, and configuration.                |
| /addrecipient <player>    | `cc.add`            | /addrecipient Stale_Muffins                    | Adds someone to the list of recipients for censorship notifications.      |
| /removerecipient <player> | `cc.remove`         | /removerecipient Stale_Muffins                 | Removes someone from the list of recipients for censorship notifications. |
| /addword <word>           | `cc.addword`        | /addword hell                                  | Adds a word to the blacklist.                                             |
| /removeword <word>        | `cc.removeword`     | /removeword hell                               | Removes a word from the blacklist.                                        |
| /listrecipients           | `cc.listrecipients` | /listrecipients                                | Displays a list of censorship notifications recipients.                   |
| /cctoggle <setting>       | `cc.toggle`         | /cctoggle useCustomMessages  /cctoggle hideLag | Toggles CleanChat configuration settings.                                                                          |