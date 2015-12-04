Sipgate has different settings in GS3 depending on the product you have registered for.

## Sipgate Basic or Sipgate Plus

Within your account at Sipgate (https://secure.sipgate.de/user/settings.php#phones) you will find all user/password information for your phone numbers.

**SIP Gateways:** 
Add "_@sipgate.de_" to your username, thus it will look like "_\<account number\>e\<ext\>@sipgate.de_".

Within the Sipgate help center you will find the supported codecs (https://secure.sipgate.de/faq/index.php?do=displayArticle&article=302&id=219)

You do not have to enter anything for _Outbound caller-ID_ if you use the MSN numbers within your user setup.
If you are modifying the _Outbound caller-ID_ do not forget the leading **^** otherwise your outgoing calls will fail as it it will match any case within a number with unpredictable results.

## Sipgate Trunk

Within your account at Sipgate (https://secure.live.sipgate.de/settings/trunking/) follow the link to your phone base line 
(https://secure.live.sipgate.de/settings/trunking/detailtrunk/for/ \<your sipgate connect account\>)

At the bottom of the page you'll find the setting for the _SIP gateway_.

**SIP Gateways:** 
Add "_@sipconnect.sipgate.de_" to your username, thus it will look like "_\<account number\>t0\@sipconnect.sipgate.de_".

**Gateway group:** 
Check the _Outbound caller-ID_ within the _Gateway Groups_ on the Sipgate sipconnect entry, it should contain the mapping to the base trunk number, where something like 
the following example could probably work for you

> ^(.*)

> 4989\<base trunk number\>$1

where we assume the country is Germany (49) the area code (89) is Munich, the base trunk number has to be replaced by you and $1 will add your extension out of the pattern (.*) in previous line.

Check the _Inbound DIDs_ within the _Gateway Groups_ to map the incoming number to the extensions of your configured users. Something like the following example could probably work for you

> ^(?:(?:49|0)89)?\<base number\>(.*)

> $1

The example says you are in Germany (49) have an area code of Munich (89) and your users/extensions have the plain extension configured (everything behind the base number).

***
[Wiki Top](/amooma/GS3/wiki)