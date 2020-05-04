# Frequent problems
Having problems? Run the troubleshooter via the button in the UI first.

## Game updates
### Game didn't update
Try clearing browser cache. If that doesn't work, try setting [Overwrite game version](https://github.com/Tibowl/KCCacheProxy/wiki/Configuration#overwrite-game-version) to `kca`, see if this fixes it. However this is not recommended for long term usage. If this fixed it, set it to the latest version number (for example, `4.5.6.2`). You can find this in the `Proxy log` and look for `http://<KC server ip>/kcs2/js/main.js?version=<version>`. You can get same effect by using VPN and temporarily disabling `Bypass checking for gadget updates on gadget server` and `Disable browser caching` (don't forget to save before entering). Re-enable these settings after disconnecting from VPN.
 
### Unable to enter game after maintenance
See [Game didn't update](#game-didnt-update).


## Unable to register a new KC account
Sorry, but you'll need a VPN for this. The request to list which servers are available or to select one is blocked behind IP block. While the proxy can mimic some of the gadget server's behavior, it can't register your server selection on KC.