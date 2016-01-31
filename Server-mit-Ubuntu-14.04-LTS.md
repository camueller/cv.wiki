In knapp 3 Monaten erscheint zwar bereits die nächste LTS-Version, aber die neue Server-Hardware ist einsatzbereit und so installiere ich als zunächst Ubuntu 14.04 LTS. Der alte Server hat bis vor einem Monat auch Infrastrukturdienste (PPPoE, DNS, DHCP) erbracht, die jetzt durch den Wechsel des Internet-Providers von der Fritzbox übernommen werden. Der neue Server ist also primär ein NAS mit Media-, Web- und Email-Diensten.

## Mail
Die Tool-Kette für eingehende Mails sieht bei mir wie folgt aus:
```
Postfix -> Procmail -> SpamAssassin -> Cyrus-Deliver
```
Diese Kette wird jetzt von hinten nach vor aufgebaut:

### Cyrus IMAP
Seit Jahren verwende ich für den Zugriff auf meine Mails den [Cyrus IMAP Server](http://cyrusimap.web.cmu.edu/imapd), der auch für Ubuntu über das Haupt-Repository verfügbar ist. Hinweise zur Installation finden sich auch auf https://help.ubuntu.com/community/Cyrus. 

Zunächst werden die benötigten Pakete installiert:
```
sudo apt-get install cyrus-imapd-2.4 sasl2-bin
```

Vor dem Anlegen der Mailboxen mit cyradm müssen noch einige Schritte erledigt werden:

1. Überprüfen, dass für ```/var/lib/cyrus``` und alle Dateien darin der owner auf ```cyrus``` und die group auf ```mail``` gesetzt ist
1. in ```/etc/default/saslauthd``` muss ```START=yes``` gesetzt werden
1. SASLAUTH-Daemon starten mit ```/etc/init.d/saslauthd start``` 
1. SASL verwendet nicht die System-User, sondern führt eine eigene User-Datenbank (normalerweise ```/etc/sasldb2```). Darin muss jeder IMAP-User angelegt werden, wobei ihm ein Passwort zugewiesen wird: ```saslpasswd2 -c <username>```
1. In ```/etc/impad.conf``` müssen dem User ```cyrus``` Adminrechte gegeben werden. Dazu darf folgende Zeile nicht auskommentiert sein: ```admins: cyrus```
1. Damit das SASL-Plugin verwendet wird, darf in ```/etc/impad.conf``` auch folgende Zeile nicht auskommentiert sein: ```sasl_auxprop_plugin: sasldb```





### Postfix
Hinweise zur Installation von Postfix finden sich auf https://help.ubuntu.com/community/Postfix.


### DKIM


Ansonsten gibt es auch eine ausführliche Beschreibung von [OpenDKIM mit Postfix](https://help.ubuntu.com/community/Postfix/DKIM).