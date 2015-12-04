Adding providers starts in the web interface with _Routes_.

You have to enter a _SIP-Gateway_ first and need some basic information from your provider. This is the most important part to connect to your provider. Read the annotations below the input masks, as they will provide some technical help. If your not familiar with regular expressions a good starting point is http://www.andymatthews.net/read/2009/10/22/A-beginners-guide-to-regular-expressions (you may find more on the web with the search term "_regular expressions for beginners_").

## Common
Give a meaningful _Title_ to ease the recognition in the config. You may want to name it like your phone or the base trunk number.

### Registrar Server
The server where your account will be authenticated and calls are routed to you. Your Provider may request to use a _Proxy_ as well (especially if you have a dialup DSL line).

### Username
This depends on your provider, some use one account for all of your phone numbers, some use a different user per phone number. Enter your password for the user.

### Dial Argument
Read the comment below the input mask. If you simply want to call to the outside world, a _SIP/{number}@{gateway}_ may be enough.

### Group
Leave empty for now.
 
### is behind NAT
Is always _yes_ if you have a dialup line (DSL) to the world.

### Codecs
Only use those which your provider supports.

See the specials below for your provider.

## Configure _Gateways groups_

Next you will need to add a gateway within _Gateway groups_ in the menu.

Add a new gateway group if not already in the list and title it with your providers _Registrar/Server_ (see before)

_Permit inbound calls_ to receive phone calls.

See the specials below for your provider.

Return to the _SIP gateways_ and set the _Group_ now to the Gateway group just added or reviewed.

## Configure _Inbound Routes_

If you add something, your entries **must** begin with a **^** otherwise you _will_ have unpredictable results.


## Provider related specials

1. [[Anbindung von Sipgate]]
1. [[Anbindung von dus.net SIP mit DDI]]

***
[Wiki Top](/amooma/GS3/wiki)