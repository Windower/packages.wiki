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