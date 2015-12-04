Adding users is the task where you add your phone extensions, too.
Either you map your MSN's directly or you configure the extension of your trunk.

If you have a trunk, remember the part within _Routes_ where you added a the _Gateway group_. Within the second line of _Inbound DIDs_ you receive the part of the previous line from _(.*)_

Choose from the menu _Administration_ -> _Users_ 

### User

Enter the username, it could be a name like "meetingroom" or somthing like "ext47". This will be the username for logging in from voip phones or other devices (like accounts on a fritzbox for example). The _User_ can not be modified later, thus use a naming which will survive for the livetime (alternatively you need to delete and recreate an other one in this case).

### Last name, Given name

The _last name, Given name_ results in the internal phone book entry.

## Ext

This is the real extension you want to connect. The _extension_ can not be altered later as said before in _User_.

## Pin 

Set a pin for the user to login at the web interface (Do not confound the pin with a password you will need to connect your phone, the pin is for the user - the password for the device comes later).

## Email

E-mail is used for sending messages (f.e. received faxes) to the extension user.

## Save

Save the record.

## Connecting the voip phone

To connect the account on the phone or other device you have to click on the _edit_ symbol and note the generated password which is not the _Pin_, but the _SIP password_.

For connecting the phone you will need the _User_, the _SIP password_, the hostname or ip address of the GS3 Box and the _Ext_(tension).
