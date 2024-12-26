### DCC
Falls diese Fehlermeldung in `/var/log/mail.log` auftaucht
```
no working DCC servers dcc1.dcc-servers.net dcc2.dcc-servers.net dcc3.dcc-servers.net
```
... kann das daran liegen, dass DCC für IPv6 konfiguriert ist, aber nur IP v4 funktioniert.
Das IP v6 konfiguiert ist erkannt man in der Datei `/var/dcc/map.txt` in der ersten Zeile:
```
IPv6 on   version=3
```

Zum Umstellen auf IP v4 muss man zunächst die alte Datei `/var/dcc/map` löschen und dann neu erstellen wie folgt:
```
rm /var/dcc/map
sudo /usr/local/bin/cdcc "new map; load /var/dcc/map.txt; IPv6 off"
```

### SpamAssassin
Wenn man die Datenbank löschen und Spam-Mails neu lernen möchte, kann man das wie folgt tun (als der User, unter dem später Spam-Assassin läuft):
```
sa-learn --clear
sa-learn --spam /var/spool/cyrus/mail/a/user/*/spam --no-sync --progress
sa-learn --sync
```

Der Cron-Job lernt täglich die manuell in den `spam`-Ordner verschobenen Mails.
```
/usr/local/bin/train_salearn_spam.sh

Train SpamAssassin (sa-learn) on mail newer then 1 days.
Started at:  Do 26. Dez 06:58:22 CET 2024

Learned tokens from 0 message(s) (1 message(s) examined)
Learned tokens from 0 message(s) (1 message(s) examined)
Learned tokens from 1 message(s) (1 message(s) examined)
Learned tokens from 1 message(s) (1 message(s) examined)
Learned tokens from 0 message(s) (1 message(s) examined)
Learned tokens from 0 message(s) (1 message(s) examined)
Learned tokens from 1 message(s) (1 message(s) examined)
Learned tokens from 0 message(s) (1 message(s) examined)
Learned tokens from 0 message(s) (1 message(s) examined)
Learned tokens from 0 message(s) (1 message(s) examined)
Learned tokens from 1 message(s) (1 message(s) examined)
Finished at: Do 26. Dez 07:00:22 CET 2024
```
