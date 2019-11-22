# Addon
* Automatically accept or decline invites.
* Send party requests which can be automatically accepted by Party Time users.
* Provide dialog for accepting and declining invites or requests and save auto accept/decline

## Commands
* /pt (i)nvite [names] - Invite a player or players to join your party.
    * `/pt invite Alice Bob`
    * `/pt i Charles`
* /pt (r)equest [name] - Send an invite request to a player.
    * `/pt request Bob`
    * `/pt r Charles`
* /pt (w)hitelist (a)dd|(r)emove [names] - Add or remove player from you auto accept whitelist.
    * `/pt whitelist add Bob`
    * `/pt w r Alice`
* /pt (b)lacklist (a)dd|(r)emove [names] - Add or remove player from you auto decline blacklist.
    * `/pt blacklist remove Bob`
    * `/pt b a Charles Alice`
* /pt auto_accept on|off - Turn on or off the auto accept invite and request function. default: on
    * `/pt auto_accept on`
* /pt auto_decline on|off - Turn on or off the auto decline invite and request function. default: off
    * `/pt auto_decline off`
* /pt default (a)sk|(w)hitelist|(b)lacklist - Set the default action for unhandled invites. default: ask
    * `/pt default ask`

## User Interface Dialogs
* Leaedr Dialog
   * Used to select new party or alliance leader, when no name is passed for `/leader` command
   * Has a button with the name of each valid option for new party and alliance leader.

    ![](https://cdn.discordapp.com/attachments/175422058228875265/647316270672510988/select_leader_dialog.PNG)

* Invite Dialog
    * Used after reciving an invite from a user who is not on the `whitelist` or `blacklist` while the default setting is `ask`
    * Has a `Remember <player name>` checkbox, checking this will add the user to the `whitelist` if the invite is accepted or the `blacklist` if it is declined.

    ![](https://cdn.discordapp.com/attachments/175422058228875265/647316239315894282/invite_dialog.PNG)