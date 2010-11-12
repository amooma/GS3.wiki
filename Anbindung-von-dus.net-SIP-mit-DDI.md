Wie binde ich eine DUStel business Leitung mit DDI an Gemeinschaft an?

Die Gateway-Gruppe mit dem Titel "SIP-GW (dus.net)" ist in der Standardinstallation bereits angelegt. ansonsten ist diese zu erstellen.

## Einrichtung im Frontend

Unter "SIP-Gateways" sind fünf Einträge zu erzeugen:

### dus.net

**Registrar:** proxy.dus.net

**Proxy:**

**Benutzername:** 00038XXXXXXX@dus.net *User-ID des Master-Accounts* 

**Paßwort:** XXgeheimXX *kann bei dus.net in den Account-Einstellungen geändert werden* 

**Ausgehende Anrufe:** ja

**Registrieren:** ja

**Wählbefehl:** SIP/{number:1}@{gateway} *steht wahrscheinlich schon drin*

**Gruppe:** SIP-GW (dus.net)

**Port:** 5060

**Hinter NAT:** ja

**RTP-Strom umlenken:** nein

**Verfügbarkeit Prüfen:** ja

**Gleichzeitige Anrufe:** 0

**DTMF-Modus:** rfc2833

**Codecs:** *wie bei dus.net eingestellt*

### dus_net_in_server_1

**Registrar:** talos.dus.net

**Proxy:** *bleibt frei*

**Benutzername:** *bleibt frei*

**Paßwort:** *bleibt frei*

**Ausgehende Anrufe:** nein

**Registrieren:** nein

**Wählbefehl:** *bleibt frei*

**Gruppe:** SIP-GW (dus.net)

**Port:** 5060

**Hinter NAT:** ja

**RTP-Strom umlenken:** nein

**Verfügbarkeit Prüfen:** nein

**Gleichzeitige Anrufe:** 0

**DTMF-Modus:** rfc2833

**Codecs:** *wie bei dus.net eingestellt*

###dus_net_in_server_2

wie in dus_net_in_server_1, bis auf

**Registrar:** zelos.dus.net

###dus_net_in_server_3

wie in dus_net_in_server_1, bis auf

**Registrar:** helilos.dus.net

### dus_net_in_server_4

wie in dus_net_in_server_1, bis auf

**Registrar:** taris.dus.net

## CLIP

Leider kommt dus.net mit RFC-konformer Caller ID nicht klar, daher ist ein Patch an der Datei /opt/gemeinschaft/etc/asterisk/e.ael notwendig.

Die Zeile

```php
   SIPAddHeader(P-Preferred-Identity: ${QUOTE(${URIENCODE(${CALLERID(name)})})} <sip:${CALLERID(num)}@${r_${r}_cid_host}>);
```

ist zu ersetzen durch:

```php
   if ( "${r_${r}_cid_host}" != "dus.net" ) {`
      // dus.net won't accept Caller ID if P-Preferred-Identity is set`
      SIPAddHeader(P-Preferred-Identity: ${QUOTE(${URIENCODE(${CALLERID(name)})})} <sip:${CALLERID(num)}@${r_${r}_cid_host}>);
   }
```

.
