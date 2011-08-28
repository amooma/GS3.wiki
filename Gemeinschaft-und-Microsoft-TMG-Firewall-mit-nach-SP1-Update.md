Bei der Verwendung von Gemeinschaft (bei mir Getestet mit Version 3.1) kann es u.a. vorkommen das Gespräche nicht einwandfrei funktionieren.
Bei meiner Installation trat das One-Way-Audio Problem auf. Eingehende Gespräche wurde korrekt aufgebaut (da vom Provider Signalisiert) während ausgehende Gespräche (von Gemeinschaft Signalisiert) nur in eine Richtung funktioniert haben. Ich konne den Gesprächspartner hören der mich aber wiederum nicht.

Die Probleme traten erst nach der Installation des SP1 für den Microsoft Treat Management Gateway 2010 auf.

Mit dieser Funktion hat Microsoft den sogenannten SIP-Application-Filter eingeführt.
Dieser Filter macht mächtig Ärger in Verbindung mit der NAT Option von Asterisk. Hier wird dann nach lust und Laune IP-Roulete gespielt. Der SIP-Filter verändert in den SIP-Paketen die IP-Adressen entsprechend des Externen Interfaces. Das führt in den Externen Paketen zu Problemen, da der Provider nicht mehr weiß wo die Pakete hingehören.

Grundlegene Infos wie man SIP im TMG Konfiguriert findet man hier:
http://technet.microsoft.com/en-us/library/ee690384.aspx

Allerdings ist in Verbindung mit Asterisk/Gemeinschaft folgenes zu beachten:

Richtet mit dem Assitenten des TMG-Servers eine SIP-Connectivität mitden Optionen ein:

"Phones Directly connect to External IP-PBX" und gebt als Phone-IP die IP eures "Gemeinschaft" Servers an, und als External PBX die eures SIP-Providers.
Dann in den SIP-Gateway Einstellungen von Gemeinschaft die Option "hinter NAT" auf Nein
stellen.
Dann sollte es funktionieren.

Bitte beachtet auch noch folgendes:

Wenn Ihr bei Anrufen auf und von Mobil-Telefonen noch Probleme habt:
https://github.com/amooma/GemeinschaftPBX/wiki/_preview

Wenn zwar telefonieren könnt aber die Wartemusik bei der Queue nicht wiedergegeben wird oder abbricht, kann auch noch dieser Artikel hilfreich sein:
http://www.amooma.de/gemeinschaft/wiki_pages/13



