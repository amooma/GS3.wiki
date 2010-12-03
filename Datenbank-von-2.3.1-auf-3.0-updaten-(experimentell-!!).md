Die Datenbank einer Standard-2.3-Installation kann auf eine frische 3.0-Installation migriert werden.

WARNUNG: Das hier besprochene Skript ist nicht intensiv getestet worden. **Entsprechend bitte nicht auf mission critic systems benutzen!!!**

Es ist nur für eine neue Installation mit eingespieltem Backup der alten Daten gedacht.

Backup your data! Wenn Sie nicht wissen wie das geht: Dann bitte gar nicht erst an ein Update denken, sondern neu auf einer anderen Hardware installieren.

Schritte:

1. 3.0 laut Anleitung installieren.
2. Datenbank "asterisk" sichern (sicher ist sicher ;-)
3. Datenbank "asterisk" löschen und mit Dump der alten Installation wieder einspielen.
4. Sicherstellen, dass die Datenbanken "asterisk_new" und "gemeinschaft_schema" NICHT existieren.
5. upgrade-2.3-to-3.0.sh aus misc/scripts ausführen.
6. Einen user in die "admins" Gruppe nehmen (/opt/gemeinschaft/scripts/gs-group-member-add)

Jetzt sollten alle Einstellungen identisch mit der alten Installation sein.

Backup machen!
Bitte Code vorher lesen!
Keine Garantie!

Der Code ist meine Privatsache und hat nichts mit Amooma zu tun!

ToDo:
Voicemails, Faxe etc kopieren.