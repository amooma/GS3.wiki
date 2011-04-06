**Ziel:** 
Wir wollen es dem Benutzer nicht zumuten, Nummern immer in der Form 49245298765 zu wählen. Es sollen also Anrufe im gleichen Ortsnetz mit 0[Rufnummer] getätigt werden, Anrufe in andere Ortsnetze mit 00[Ortsnetznummer][Rufnummer] und internationale Anrufe mit 000[Landevorwahl][Ortsnetznummer][Rufnummer]. Ich bilde damit das Verhalten der bisherigen Telefonanlage nach.



Zuerst brauchen wir 1 SIP-Gateway und 2 ISDN-Gateways.


SIP: Dies ist das normale Antilo-GW, über das die Anrufe auch reinkommen. Hier ist der Wählbefehl wichtig: 
`SIP/{number:3}@{gateway}`


**Nun die ISDN-Gateways (geht vielleicht auch mit SIP-Gateways?):**


_1) Name z.B. "Antilo-national"_

Hier wollen wir in ein anderes Ortsnetz wählen.

Typ: beliebig

Port: beliebig

ausgehende Anrufe zulassen: ja

Wählbefehl: `SIP/49{number:2}@1[Antilo-IP]` Bei Antilo-IP einfach die IP eintragen, die ihr von eurem Anbieter erhalten habt.

Gruppe: machen wir gleich


_2) Name z.B. "Antilo-Ortsnetz"_

Hier wollen wir im eigenen Ortsnetz wählen.

Wie oben, außer dem Wählbefehl: `SIP/492452{number:1}@[Antilo-IP]` Landes- und Ortsvorwahl entsprechend eures Standortes abändern.


**Nun die Gateway-Gruppen.**

Alle drei Gateways in eine jeweils eigene Gruppe packen.

Hier müssen wir uns um die ausgehende Caller-ID kümmern:

Antilo-SIP: `s/^(.*)/0049245212345$1/` Vorwahlen wieder entsprechend anpassen.

Antilo-national: `s/^(.*)/0245212345$1/`

Antilo-Ortsnetz: `s/^(.*)/97606$1/`


**Jetzt erledigen wir das ausgehende Routing:**

^000 - Antilo international - routen über Antilo-SIP

^00 - Antilo national - routen über Antilo-national

^0 - Antilo Ortsnetz - routen über Antilo-Ortsnetz


Das sollte es gewesen sein! 

