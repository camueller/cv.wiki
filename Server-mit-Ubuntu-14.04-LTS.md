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
1. in ```/etc/default/saslauthd``` muss ```START=yes``` und ```MECHANISMS="sasldb"``` gesetzt werden
1. SASLAUTH-Daemon starten mit ```/etc/init.d/saslauthd start``` 
1. SASL verwendet nicht die System-User, sondern führt eine eigene User-Datenbank (normalerweise ```/etc/sasldb2```). Darin muss jeder IMAP-User angelegt werden, wobei ihm ein Passwort zugewiesen wird: ```saslpasswd2 -c <username>```. Initial muss mindestens der User ```cyrus``` angelegt werden.
1. in ```/etc/impad.conf``` müssen folgende Anpassungen vorgenommen werden:
  1. Zeile ```admins: cyrus``` darf nicht auskommentiert sein, damit der User ```cyrus``` Adminrechte erhält 
  1. Zeile ```sasl_auxprop_plugin: sasldb```darf nicht auskommentiert sein, damit das SASL-Plugin verwendet wird
  1. den Pfad zum privaten Schlüssel setzen: ```tls_cert_file: /etc/ssl/certs/mueller-family.pem```
  1. den Pfad zum Zertifikat setzen: ```tls_key_file: /etc/ssl/private/mueller-family.key```
1. in ```/etc/cyrus.conf``` sollten in der Sektion ```SERVICES``` nur folgende Services aktiviert sein (alle anderen auskommentieren):
  1. imaps (für IMAP über SSL)
  1. lmtpunix
  1. notify
1. Nach einem Neustart mit ```sudo /etc/init.d/cyrus-imapd start``` wartet der IMAP server an Port 993 auf SSL-gesicherte Verbindungsanfragen (anstatt an 143 auf ungesicherte). Siehe auch ￼http://www.denkweite.de/2008-03-04/cyrus-imap-mit-ssl-ausstatten .

Die User-Administration erfolgt über ```cyradm```, das wie folgt gestartet wird:
```
cyradm --user cyrus localhost
```
Jetzt kann man für jeden Mail-User dessen Mailbox anlegen mit:
```
localhost>cm user.<username>
```
Für die verschlüsselte Übertragung muss der User ```cyrus``` in die Gruppe ```ssl-cert``` aufgenommen werden, damit er den privaten Schlüssel lesen kann:
```
sudo usermod -a -G ssl-cert cyrus
```





### Postfix
Hinweise zur Installation von Postfix finden sich auf https://help.ubuntu.com/community/Postfix.


### DKIM


Ansonsten gibt es auch eine ausführliche Beschreibung von [OpenDKIM mit Postfix](https://help.ubuntu.com/community/Postfix/DKIM).

## MiniDLNA
Damit ich meine Videos am Fernseher (via Kodi auf dem Fire TV Stick) sehen kann, brauche ich einen DLNA-Server.
Ich verwende den leichtgewichtigen [MiniDLNA](https://sourceforge.net/projects/minidlna), der in den Ubuntu-Repositories enthalten ist und dementsprechend einfach installiert werden kann:
```
sudo apt-get install minidlna
```
Danach sind noch einige Anpassungen der Konfiguration in ```/etc/minidlna.conf``` vorzunehmen:
```
media_dir=A,/home/user/Music    # Use A, P, and V to restrict media 'type' in directory
media_dir=P,/home/user/Pictures
media_dir=V,/home/user/Videos
friendly_name=Laptop            # Optional
db_dir=/var/cache/minidlna      # Needs to be un-commented
log_dir=/var/log                # Needs to be un-commented
inotify=yes                     # 'no' for less resources, restart required for new media
```
Jetzt kann der MiniDLNA-Server gestartet werden:
```
sudo /etc/init.d/minidlna start
```
Der MiniDLNA-Server scannt jetzt die Media-Verzeichnisse und aktualisiert die Datenbank.
Das Ergebnis des Scans kann man im Web-Browser unter http://server:8200 sehen.
Ein erneuter Scan kann erzwungen werden mit
```
sudo /etc/init.d/minidlna force-reload
```

Hinweise zur Installation von MiniDLNA finden sich auf https://help.ubuntu.com/community/MiniDLNA.