Die Datenbank einer 2.3.X Installation kann auf eine frische 3.0 Installation migriert werden.

Schritte:

1. 3.0 laut Anleitung installieren.
2. Datenbank "asterisk" sichern (sicher ist sicher ;-)
3. Datenbank "asterisk" löschen und mit Dump der alten Installation wieder einspielen.
4. Sicherstellen, dass die Datenbanken "asterisk_new" und "gemeinschaft_schema" NICHT existieren.
5. upgrade-2.3-to-3.0.sh aus misc/scripts ausführen.
6. Einen user in die "admins" Gruppe nehmen (/opt/gemeinschaft/scripts/gs-group-member-add)

Jetzt sollten alle Einstellungen identisch mit der alten Installation sein.

ToDo:

Voicemails, Faxe etc kopieren.


