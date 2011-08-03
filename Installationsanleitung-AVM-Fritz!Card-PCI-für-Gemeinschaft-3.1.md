Oft steht die Frage mit der Installation einer ISDN-Karte von AVM. Da
auch ich eine billige AVM Fritz!Card PCI verbaut habe, hier meine
Erfahrungen: Die Installation war nicht gerade trivial, aber wenn man
das geschafft hat funktioniert auch eine einfache Fritz!Card PCI
tatellos. Sogar die Sprachqualität ist erstaunlich gut und auch für
Business-Anlagen völlig akzeptabel.

Hier die Anleitung:

1. Installation von Debian 6.0 (Squeeze) in der minimalen Textversion
von http://www.debian.org

2. Installation von Gemeinschaft 3.1 entsprechend der Anleitung
https://github.com/amooma/GemeinschaftPBX

3. cd /tmp

4. wget https://belug.de/~lutz/pub/fcpci/fritz-fcpci-2.6.31.tar.bz2

5. aptitude install build-essential capiutils libcapi20-dev bzip2
linux-headers-`uname -r`

6. tar xvjf fritz-fcpci-2.6.31.tar.bz2

7. cd fritz-fcpci-2.6.31

8. rm fcpci-lib.o

9.1. ln -s 64_fcpci-lib.o fcpci-lib.o   für ein 64-Bit Debian bzw.

9.2. ln -s 32_fcpci-lib.o fcpci-lib.o   für ein 32-Bit Debian

10. cd ../fcpci_src

11. make clean

12. make all

13. mkdir /lib/modules/`uname -r`/extra

14. cp fcpci.ko /lib/modules/`uname -r`/extra/

15. depmod -a

16. modprobe -rf fcpci

17. modprobe -rf avmfritz

18. modprobe -v fcpci

19. touch /etc/modprobe.d/blacklist-avmfritz.conf

20. echo "blacklist avmfritz" >> /etc/modprobe.d/blacklist-
avmfritz.conf

21. Die FRITZ!Card für CAPI bekannt machen, die Raute (#) vor dem
Eintrag entfernen in Zeile 12 in
/etc/isdn/capi.conf:
fcpci           -               -       -       -       -       -

22. CAPI und das fcpci-Modul beim Systemstart automatisch laden durch
einen Eintrag in /etc/modules:
# Fritz!Card
capidrv
capi
fcpci

23. capiinit start

24. mit capiinfo prüfen, ob alles richtig installiert wurde
(BChannels: 2 sollte enthalten sein). Das sieht etwa so aus:

Number of Controllers : 1
Controller 1:
Manufacturer: AVM GmbH
CAPI Version: 2.0
Manufacturer Version: 3.11-07  (49.23)
Serial Number: 1000001
BChannels: 2
...

25. Um sicherzustellen, dass beim Neustart alle Treiber und Module
mitgestartet werden, kann nun ein Reboot durchgeführt werden. Danach
nochmal mit capiinfo überprüfen, ob obige Ausgabe kommt.

26. Damit Gemeinschaft 3.1 mit CAPI was anfangen kann ist die Datei

/opt/gemeinschaft-source-3.1/opt/gemeinschaft/etc/asterisk/
modules.conf

mit folgenden Einträgen zu ergänzen:

load => res_features.so
; load => chan_capi.so

Und in der "Global Section" sollte folgendes stehen:

chan_capi.so=yes

27. Jetzt sollte man in Gemeinschaft 3.1 die "Eingehenden Routen" und
Ausgehenden Routen "Routen & LCR" überprüfen und ggf. an seine
Anforderungen anpassen. z.B. für eingehende Routen in "ISDN (BRI)" für
Muster ^12345$ (=MSN 12345) und 9999 für das Ziel (hier Admin-
Account). Testweise kann man unter "Routen & LCR" ist bei Muster ^0
bei Gruppe [alle] und bei Gateway "ISDN (BRI)" einstellen.

28. Die ISDN-Gateway-Gruppe "ISDN (BRI)" sollte einen Haken bei
"eingehende Anrufe zulassen" haben. Bei ISDN-Gateways "BRI Port 1..."
muss der Typ auf CAPI gestellt und ein Haken bei "ausgehende Anrufe
zulassen" gesetzt werden.

28. Fertig! Jetzt testen: ausgehende Rufnummern sollten mit einer
zusätzlichen 0 für die Amtsholung gewählt werden. Die oben definierte
MSN 12345 klingelt nun bei eigehenden Anrufen am Account 9999.

Wenns auch bei Euch geklappt hat, bitte ich um ein kurzes Feedback.
Danke!