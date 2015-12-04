Make screenshots of the new setup before you modify anything as these will be helping examples if things go wrong!

We recommend a screenshot backup at least of the _Gateway group_, _SIP gateways_, and all _routing_ examples. Also do a backup of _/etc/gemeinschaft_ to _/etc/gemeinschaft.example_ before modifiying the setup on the command line.

If you have done so, you may safely delete all entries which you do not need for your personal setup, within

* Routes
* Administration - > Users

and start with the configuration of your needs.

## Basics

## Incoming calls

Do receive calls from the outer world you need at least:
a provider -> a user/extension -> a phone

Spoken in terms of GS3 you need to configure at least in the web interface Menu choose ...

_Routes_ for the Provider

> configure a _SIP gateway_ -> an entry in _Gateway group_ -> check _Inbound routes_

_Administration_ for adding an extension/user

> configure a _User_ -> physically connect and configure your phone

## Outgoing calls

To make a call to the outer world you need to configure at least:
a phone -> a user/extension -> a provider

Spoken in terms of GS3 you need to configure at least in the web interface menu choose ...

_Routes_ for the provider (might be already done in the previous step)

> configure a _SIP gateway_ -> an entry in _Gateway group_ -> check _Routes & LCR_

_Administration_ for the extension/user (might be done in the previous step)

> configure a _User_ 

Follow the wiki menu track ...

***
[Wiki Top](/amooma/GS3/wiki)