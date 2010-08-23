Es gibt seit der 3.0 ein rudimentäres Provisioning für Twinkle.

Über einen einfachen wget Aufruf kann eine komplette Konfigurationsdatei für Twinkle erzeugt werden.

Wechsenlde Arbeitsplätze sind damit kein Problem mehr.

Beispiel für Autostart script:

-----------------------------
cd ~/.twinkle 
wget "http://GS_PROV_HOST/gemeinschaft/prov/twinkle/?login_user=hans&login_pwd=123" -O ~/.twinkle/hans.cfg
twinkle -f hans
------------------------------
Um Sicher zu stellen, dass man nicht an einem provisionierten Hardphone gleichzeitig angemeldet ist, kann man einfach direkt *0* wählen.

Dadurch wird man am Hardphone abgemeldet.

Das lässt sich durch folgende Erweiterung auch automatisch machen:

-------------------
cd ~/.twinkle 
wget "http://GS_PROV_HOST/gemeinschaft/prov/twinkle/?login_user=hans&login_pwd=123" -O ~/.twinkle/hans.cfg
twinkle -f hans
twinkle --call "*0*" --immediate
--------------------

