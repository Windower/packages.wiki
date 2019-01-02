# Addon
* Automatically accept or decline invites.
* Send party requests which can be automatically accepted by Party Time users.
* Provide dialog for accepting and declining invites or requests and save auto accept/decline

## Commands
* /pt (i)nvite [names] - Invite a player or players to join your party.\ (ex: `/pt i Alice Bob`)
* /pt (r)equest [name] - Send an invite request to a player.  (ex: `/pt r Bob`)
* /pt (w)hitelist (a)dd|(r)emove [names] - Add or remove player from you auto accept whitelist.  (ex: `/pt w add Alice`)
* /pt (b)lacklist (a)dd|(r)emove [names] - Add or remove player from you auto decline blacklist.  (ex: `/pt b remove Bob`)
* /pt auto_accept on|off - Turn on or off the auto accept invite and request function. default: on  (ex: `/pt auto_accept on`)
* /pt auto_decline on|off - Turn on or off the auto decline invite and request function. default: off  (ex: `/pt auto_decline off`)
* /pt default (a)sk|(w)hitelist|(b)lacklist - Set the default action for unhandled invites. default: ask  (ex: `/pt default ask`)