In knapp 3 Monaten erscheint zwar bereits die nächste LTS-Version, aber die neue Server-Hardware ist einsatzbereit und so installiere ich als zunächst Ubuntu 14.04 LTS. Der alte Server hat bis vor einem Monat auch Infrastrukturdienste (PPPoE, DNS, DHCP) erbracht, die jetzt durch den Wechsel des Internet-Providers von der Fritzbox übernommen werden. Der neue Server ist also primär ein NAS mit Media-, Web- und Email-Diensten.

## syslog-ng
Ubuntu bringt standardmässig ```rsyslog``` als Syslog-Dienst mit. Die Logik in der Konfigurationsdatei erschliesst sich mir beim besten Willen nicht. Das könnte mir eigentlich egal sein, wenn an der Konfiguration nichts geändert werden müsste. Allerdings werden alle Log-Einträge von Cyrus-IMAP nach ```/var/log/messages``` geschrieben, sodass dort wichtige Log-Einträge untergehen.

Also zurück zum guten alten [syslog-ng](https://wiki.ubuntuusers.de/syslog-ng/). Leider lies sich ```rsyslog``` nicht deinstallieren, weil das Paket ```ubuntu-minimal``` davon abhängt. Dabei handelt es sich jedoch um ein Meta-Paket mit etwas Dokumentation. Wenn man es nicht entfernt, und das Deinstallieren von ```rsyslog``` erzwingt, bekommt man bei jedem Auf von ```apt``` Warnungen über nicht erfüllte Abhängigkeiten.

Deshalb habe ich zunächst das Paket ```ubuntu-minimal``` entfernt:
```
sudo dpkg -r ubuntu-minimal
```
Danach konnte rsyslog entfernt werden:
```
sudo dpkg --purge --force-all rsyslog
```
Jetzt kann man syslog-ng installieren:
```
sudo apt-get install syslog-ng-core syslog-ng
```
In ```/etc/syslog-ng.conf``` habe ich folgende Anpassungen gemacht:
- Filter hinzugefügt: ```filter f_cyrus { program("(imap.*|ctl_cyrusdb|master|lmtp|cyr_*|tls_prune)"); };```
- Filter hinzugefügt: ```filter f_not_cyrus { not filter(f_cyrus); };```
- Filter hinzugefügt: ```filter f_lmtp { program("lmtp"); };```
- Log angepasst: ```log { source(s_src); filter(f_not_cyrus); filter(f_syslog3); destination(d_syslog); };```
- Log hinzugefügt: ```log { source(s_src); filter(f_cyrus); destination(d_cyrus); };```
- Log angepasst: ```log { source(s_src); filter(f_not_cyrus); filter(f_messages); destination(d_messages); };```

Danach mit ```kill -s HUP <PID des syslog-ng-Prozesses>``` das erneute Lesen der Logging-Konfiguration erzwungen und schon landen die Cyrus-Logeinträge in den richtigen Dateien.

## Mail
Die Tool-Kette für eingehende Mails sieht bei mir wie folgt aus:
```
eingehend: Postfix -> Procmail -> SpamAssassin -> Cyrus-Deliver
ausgehend: Postfix -> DKIM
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
Um ausschließlich die Zustellbarkeit von Mails in Mailboxen zu testen, kann man ein Mail-File an cyrdeliver pipen:
```
sudo bash
cat mail.msg | /usr/sbin/cyrdeliver -a musteruser -m user.musteruser
```

### SpamAssassin
In der Vergangenheit habe ich sehr gute Erfahrungen mit [SpamAssassin](http://spamassassin.apache.org/) zum Erkennen von Spam-Mails gemacht, welche dann von Procmail gleich in den Spam-Folder verschoben wurden. SpamAssassin kann aus den Ubuntu-Repositories installiert werden:
```
sudo apt-get install spamassassin
```
Wenn man ein Verzeichnis mit Spam-Mails vorhanden ist, kann man Spam-Assassin diese einmalig zum Lernen geben, damit er ähnliche Mails künftig selbst als Spam zu erkennen kann:
```
$ /usr/bin/sa-learn --spam /var/spool/cyrus/mail/a/user/xxx/spam --no-sync
Learned tokens from 12055 message(s) (12055 message(s) examined)
/usr/bin/sa-learn --sync
```
Außerdem sollte er von vorhandenen Nicht-Spam-Mails (alias "ham"-Mails) lernen:
```
$ /usr/local/bin/train_salearn_ham.sh > /var/log/ham.log 2>&1
```
Das Script ```/usr/local/bin/train_salearn_ham.sh``` durchsucht dabei alle Mail-Unterordner außer Spam/Trash/Papierkorb und lernt diese Mails als Ham-Mails. Das Script sieht wie folgt aus, wobei man für das initiale Lernen die auskommentierte Zeile einkommentieren und die einkommentierte Zeile auskommentieren muss:
```
#!/bin/bash

FIND=/usr/bin/find
GREP=/bin/grep
SALEARN=/usr/bin/sa-learn

BASE="/var/spool/cyrus/mail"
DAYS=3

echo ""
echo "Train SpamAssassin (sa-learn) on mail newer then ${DAYS} days."
echo "Started at: " `date`
echo ""

DIRS=`${FIND} ${BASE} -mindepth 4 -type d | ${GREP} -v "spam\|Trash\|Papierkorb"`

for DIR in ${DIRS}
do
  # only one line in this loop should be uncommented!

  # uncomment to scan all files in DIRS 
  # ${SALEARN} --no-sync --ham $DIR

  find $DIR -maxdepth 1 -type f -name '[0-9]*' -mtime -$DAYS -exec ${SALEARN} --no-sync --ham {} \;

done
${SALEARN} --sync

echo "Finished at:" `date`
echo ""
```

Das Script ```/usr/local/bin/train_salearn_spam.sh``` für das Lernen der neu hinzugekommenen Spam-Mails sieht wie folgt aus:
```
#!/bin/bash

FIND=/usr/bin/find
SALEARN=/usr/bin/sa-learn

BASE="/var/spool/cyrus/mail"
DAYS=3

echo ""
echo "Train SpamAssassin (sa-learn) on mail newer then ${DAYS} days."
echo "Started at: " `date`
echo ""

DIRS=`${FIND} ${BASE} -type d -name spam`

for DIR in ${DIRS}
do
    find $DIR -type f -name '[0-9]*' -mtime -$DAYS -exec ${SALEARN} --spam {} \;
done

echo "Finished at:" `date`
echo ""
```
Beide Script sollten durch Anlegen der Cron-Datei ```/etc/cron.d/sa-learn``` mit nachfolgendem Inhalt täglich aufgerufen werden:
```
0 2 * * * cyrus /usr/local/bin/train_salearn_ham.sh > /var/log/ham.log 2>&1
0 3 * * * cyrus /usr/local/bin/train_salearn_spam.sh > /var/log/spam.log 2>&1
```

Den Lern-Status kann man jederzeit wie folgt prüfen:
```
$ sa-learn --dump magic
0.000          0          3          0  non-token data: bayes db version
0.000          0      12044          0  non-token data: nspam
0.000          0      19463          0  non-token data: nham
0.000          0    1700039          0  non-token data: ntokens
0.000          0  949336973          0  non-token data: oldest atime
0.000          0 1485625031          0  non-token data: newest atime
0.000          0 1485626399          0  non-token data: last journal sync atime
0.000          0 1485620566          0  non-token data: last expiry atime
0.000          0          0          0  non-token data: last expire atime delta
0.000          0          0          0  non-token data: last expire reduction count
```
Nachfolgende Plugins unterstützen SpamAssassin bei der Erkennung von Spam-Mails:

#### Razor
[Razor](http://razor.sourceforge.net) ist ein Anti-Spam-Netzwerk auf Basis von Prüfsummen, das direkt aus den Ubuntu-Repositories installiert werden kann:
```
sudo apt-get install razor
```
In ```/etc/spamassassin/local.cf``` muss die Verwendung von Razor noch aktiviert werden:
```
#razor
use_razor2 1
razor_config /etc/razor/razor-agent.conf
```
Hinweise zum Installieren von Razor auf Basis der aktuellen Sourcen finden sich [hier](https://help.atmail.com/hc/en-us/articles/204278300-Improving-spam-detection-using-Razor-for-Spamassassin).

#### Pyzor
Auch [Pyzor)(https://github.com/SpamExperts/pyzor) ist ein Anti-Spam-Netzwerk auf Basis von Prüfsummen, das direkt aus den Ubuntu-Repositories installiert werden kann:
```
sudo apt-get install pyzor
```
In ```/etc/spamassassin/local.cf``` muss die Verwendung von Pyzor noch aktiviert werden:
```
#pyzor
use_pyzor 1
pyzor_path /usr/bin/pyzor
```

#### DCC
Im Gegensatz zu den beiden vorgenannten Plugins ist DCC nicht direkt aus den Ubuntu-Repositories installierbar.
Die manuelle Installation läuft wie folgt ab:
```
cd /tmp
wget http://www.dcc-servers.net/dcc/source/dcc-dccproc.tar.Z 
tar xzvf dcc-dccproc.tar.Z
cd dcc-dccproc-*
./configure
make
sudo make install
sudo chown -R postfix:postfix /var/dcc
sudo ln -s /var/dcc/libexec/dccifd /usr/local/bin/dccifd
```
In ```/etc/spamassassin/local.cf``` muss die Verwendung von DCC noch aktiviert werden:
```
#dcc
use_dcc 1
dcc_path /usr/local/bin/dccproc
```
Ausserdem muss das DCC-Plugin in SpamAssassin noch registriert werden in ```/etc/spamassassin/v310.pre```:
```
[...]
# DCC - perform DCC message checks.
#
# DCC is disabled here because it is not open source.  See the DCC
# license for more details.
#
loadplugin Mail::SpamAssassin::Plugin::DCC
[...]
```

Abschliessend sollte die SpamAssassin-Konfiguration auf Korrektheit überprüft werden mit:
```
spamassassin --lint
```
Dabei sollten keine Fehlermeldungen angezeigt werden.
Danach kann SpamAssassin die aktuelle Konfiguration downloaden durch den Befehl:
```
sa-update --no-gpg
```
Grunsätzlich sollte das durch einen Cron-Job erledigt werden. Dazu muss lediglich in ```/etc/default/spamassassin``` der Cron-Job aktiviert werden:
```
CRON=1
```

### ProcMail
[ProcMail](http://www.procmail.org) ist ein sogenannte Mail Delivery Agent (MDA) und kann direkt aus dem Ubuntu-Repository installiert werden:
```
sudo apt-get install procmail
```
Ich verwende Procmail, um lokale Mails an SpamAssassin zu übergeben und danach entweder in die User-Inbox oder der User-Spamfolder einzustellen (letzterer muss dazu bei jedem User vorhanden sein). Dazu ist eine Datei ```/etc/procmailrc``` mit folgendem Inhalt zu erstellen:

```
:0fw:
* < 256000
| /usr/bin/spamassassin
INCLUDERC=/home/$CYUSER/.procmailrc

:0:
* ^X-Spam-Status: Yes
| /usr/sbin/cyrdeliver -a $CYUSER -m user.$CYUSER.spam

:0w
| /usr/sbin/cyrdeliver -a $CYUSER -m user.$CYUSER
```
Durch das INCLUDERC ist es jedem User freigestellt, durch eine Datei ```~/.procmailrc``` selbst in die Mailverarbeitung einzugreifen, z.B. um bestimmte Mails in andere Ordner zu verschieben:
```
:0:
* ^TOdev@snipsnap.dev.java.net
| /usr/sbin/cyrdeliver -a $CYUSER -m user.$CYUSER.projects.snipsnap.dev
```
Um die gesamte Kette hinsichtlich der Zustellbarkeit von Mails in Mailboxen zu testen, kann man ein Mail-File and procmail pipen:
```
sudo bash
cat mail.msg | procmail CYUSER=musteruser CYDOMAIN=mustermann.de
```

### Postfix
Hinweise zur Installation von Postfix finden sich auf https://help.ubuntu.com/community/Postfix.
Trotzdem beschreibe ich hier die Punkte, auf die es bei der Installation ankommt.
Damit es später Fehlermeldungen nicht zu Fehlermeldungen wie
```
postfix/smtpd[2706]: warning: SASL authentication failure: cannot connect to saslauthd server: Permission denied
```
kommt, muss der User ```postfix``` noch einigen Gruppen zugewiesen werden:
```
sudo usermod -a -G sasl postfix
sudo usermod -a -G ssl-cert postfix
```
Damit Postfix lokale Mails an Procmail übergibt, muß zunächst ein "Procmail"-Service in Postfix durch Hinzufügen folgender Zeile in ```/etc/postfix/master.cf``` definiert werden:
```
procmail  unix  -       n       n       -       -       pipe
  flags=R user=cyrus argv=/usr/bin/procmail CYUSER=${user} CYDOMAIN=${domain}
```
Damit dieser Service für die Zustellung zu den Mailboxen verwendet wird, muß der "mailbox_transport" in  ```/etc/postfix/main.cf``` auf den Namen des soeben angelegten ```procemail```-Service gesetzt werden:
```
mailbox_transport = procmail
```
Durch Angabe eines Mappings für den Konfigurationsparameter ```local_recipient_maps```, in dem lokale Mail-Empfänger gelistet sind, kann Postfix Mails an unbekannte Empfänger direkt abweisen. Die Datei sieht wie folgt aus (die zweite Spalte - hier immer das Zeichen "-" wird von Postfix ignoriert):
```
a@b.com -
...
```
Nach Änderungen an dieser Datei nicht vergessen:
```
sudo postmap local_recipient_maps
```
Bei Verwendung mehrer Domains und/oder von virtuellen Usern müssen diese auf vorhandene Mailboxen gemappt werden. Dies passiert in der Datei, die für den Konfigurationsparameter ```virtual_alias_maps``` angegeben ist:
```
a@b.com amailbox
...
```
Damit Postfix Mails an unbekannte Empfänger für lokale Domains abweisen kann, müssen die gültigen Empfänger benannt werden in ```/etc/postfix/valid_recipients``` (Aufruf von ```postmap``` anschliessend nicht vergessen):
```
a@xxx.de -
b@yyy.de -
```

Weitere Infos dazu gibt es auf ￼http://www.postfix.org/VIRTUAL_README.html

Ohne SMTP AUTH verweigern die meisten SMTP-Server die Annahme von Mails, die von einer IP-Adresse stammen, welche zu einem Einwahl-Adress-Pool gehört. Deshalb verwende ich SMTP AUTH um meine Mails zunächst meinem ISP zu übergeben (Parameter ```relayhost``` in  ```/etc/postfix/main.cf```). Die Datei mit Zugangsdaten des ISPs ist im Parameter ```smtp_sasl_password_maps``` angegeben.

SMTP AUTH benötige ich auch, um remote (z.B. vom Handy aus) Emails über meinen SMTP-Server verschicken zu können. Zur Authentifizierung wird dabei SASL verwendet, was in ```/etc/postfix/master.cf``` definiert werden muß:
```
smtp      inet  n       -       -       -       -       smtpd
  -o smtpd_sasl_auth_enable=yes
```
Ebenfalls in dieser Datei muss der Mail-Versand für authentifizierte Benutzer aktiviert werden:
```
submission inet  n       -       -       -       -       smtpd
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
```
Weiterhin muss in ```/etc/default/saslauthd``` eingestellt werden, dass der SASL-Server für Postfix parametrisiert wird:
```
OPTIONS="-c -m /var/spool/postfix/var/run/saslauthd"
```
In ```/etc/postfix/sasl/smtpd.conf``` muss folgender Inhalt enthalten sein:
```
pwcheck_method:saslauthd
mech_list: PLAIN LOGIN
saslauthd_path: /var/run/saslauthd/mux
autotransition:true
```
Möchte man Mail mit bestimmten Absender-Domains blockieren, kann man das in ```sender_access``` tun (Aufruf von ```postmap``` anschliessend nicht vergessen.
```
abc.de REJECT
```
Wenn in ```/etc/postfix/main.cf``` im Parameter ```alias_database``` eine Alias-Datenbank gesetzt ist, muss diese mit dem Befehl 
```
sudo newaliases
```
gebaut werden, sonst kommt es zu Fehlern wie
```
Feb  7 09:31:28 server postfix/local[2831]: warning: hash:/etc/aliases is unavailable. open database /etc/aliases.db: No such file or directory
Feb  7 09:31:28 server postfix/local[2831]: warning: hash:/etc/aliases: lookup of 'axel' failed
Feb  7 09:31:28 server postfix/local[2831]: DD50B1416D1: to=<axel@mueller-family.de>, relay=local, delay=0.06, delays=0.03/0.01/0/0.02, dsn=4.3.0, status=deferred (alias database unavailable)
```

Um bei eingehenden Mails die [Sender Policy Framework (SPF)](http://www.openspf.org)-Prüfung zu aktivieren, muss 
zunächst eine SPF-Erweiterung für Postfix installiert werden:
```
sudo apt-get install postfix-policyd-spf-python
```
In ```/etc/postfix/main.cf``` wird dann folgende Zeile hinzugefügt:
```
policy-spf_time_limit = 3600s
```
Ausserdem muss eine Zeile zu den ```smtpd_recipient_restrictions``` hinzugefügt werden, damit die SPF-Prüfung berücksichtigt wird:
```
smtpd_recipient_restrictions =
     ...
     permit_sasl_authenticated
     permit_mynetworks
     reject_unauth_destination
     check_policy_service unix:private/policy-spf
     ...
```
In ```/etc/postfix/master.cf``` muss folgender Eintrag hinzugefügt werden:
```
policy-spf  unix  -       n       n       -       -       spawn
     user=nobody argv=/usr/bin/policyd-spf
```
Eine detaillierte Beschreibung findet sich unter https://help.ubuntu.com/community/Postfix/SPF .

### DKIM
Unter Ubuntu bietet sich dazu das Paket ```opendkim``` an, mit dem ausgehende Mails signiert und eingehende Mails verifiziert werden können:
```
sudo apt-get install opendkim
```
Damit ```postfix``` auf ```OpenDKIM``` zugreifen kann, muss das Socket-Verzeichnis mit den richtigten Rechten angelegt werden:
```
sudo mkdir -p /var/spool/postfix/var/run/opendkim
sudo chown opendkim:opendkim /var/spool/postfix/var/run/opendkim
sudo usermod -a -G opendkim postfix
```
Damit das Zusammenspiel mit postfix klappt, sollte ``/etc/opendkim.conf``` wie folgt aussehen:
```
# This is a basic configuration that can easily be adapted to suit a standard
# installation. For more advanced options, see opendkim.conf(5) and/or
# /usr/share/doc/opendkim/examples/opendkim.conf.sample.
Socket                  local:/var/spool/postfix/var/run/opendkim/opendkim.sock
# Log to syslog
Syslog                  yes
SyslogSuccess           Yes
LogWhy                  Yes
# Required to use local socket with MTAs that access the socket as a non-
# privileged user (e.g. Postfix)
UMask                   002

# Sign for example.com with key in /etc/mail/dkim.key using
# selector '2007' (e.g. 2007._domainkey.example.com)
Domain                  mueller-family.de,avanux.de,androflight.com
KeyFile                 /etc/mail/dkim.key
Selector                20090917

# Commonly-used options; the commented-out versions show the defaults.
#ADSPAction            continue
InternalHosts           /etc/mail/dkim.internalhosts
AutoRestart             yes
Background              yes
Canonicalization        simple
DNSTimeout              5
Mode                    sv
SignatureAlgorithm      rsa-sha256
SubDomains              no
SoftwareHeader          yes

# Always oversign From (sign using actual From and a null From to prevent
# malicious signatures header fields (From and/or others) between the signer
# and the verifier.  From is oversigned by default in the Debian pacakge
# because it is often the identity key used by reputation systems and thus
# somewhat security sensitive.
OversignHeaders         From
```
Der Parameter
* Domain listet die Domains, für die Mails signiert werden sollen.
* KeyFile enthält den Pfad zum Private Key.
* Selector bestimmt einen Key-Selektor, der in die Signatur eingeht und bei mehreren Keys für eine Domain (z.B. Key-Versionen) den zum Verifizieren zu verwendenden Key bestimmt.

Der Key selbst wird mit ```openssl``` (gleichnamiges Package) erzeugt, wobei erst der Private Key erzeugt wird und daraus der Public Key. Der Private Key wird dann in die in der Datei ```/etc/dkim-filter.conf``` angegebene Datei ```/etc/mail/dkim.key``` kopiert und die Permissions entsprechend gesetzt:
```
openssl genrsa -out private.key 1024
openssl rsa -in private.key -out public.key -pubout -outform PEM
sudo cp private.key /etc/mail/dkim.key
sudo chmod 0400 /etc/mail/dkim.key
sudo chown dkim-filter /etc/mail/dkim.key
```
Nachdem ```opendkim``` gestartet wurde mit
```
sudo service opendkim start
```
sollte OpenDKIM am Socket auf Anfragen warten:
```
$ netstat -nl | grep opendkim
unix  2      [ ACC ]     STREAM     LISTENING     32030    /var/spool/postfix/var/run/opendkim/opendkim.sock
```
Damit Postfix darauf zugreifen kann, müssen die Permissions des Sockets noch gesetzt werden:
```
sudo chmod 775 /var/spool/postfix/var/run/opendkim/opendkim.sock
```
Für DKIM muss ```/etc/postfix/main.cf``` noch um folgende Zeilen ergänzt werden:
```
# Enable milter for OpenDKIM
milter_protocol = 6
milter_default_action = accept
smtpd_milters = unix:/var/run/opendkim/opendkim.sock
non_smtpd_milters = $smtpd_milters
```
Wenn jetzt noch ```postfix``` mit
```
sudo service postfix restart
```
neu gestartet wurde, müßten alle ausgehenden Mails signiert werden, d.h. im Mail-Header müßten sich folgende Einträge finden:
```
DKIM-Filter: OpenDKIM Filter v2.9.1 server C80611416F5
DKIM-Signature: v=1; a=rsa-sha256; c=simple/simple; d=mueller-family.de;
	s=20090917; t=1454849511;
	bh=pZVAgUGLf9kNJOXwuWJaesXInGSukzQRD9YCUHrLS7k=;
	h=To:From:Subject:Date:From;
	b=ls0UFospA9Hs7e/WNTsvyP4lM5KI7uyxBH62tCMAHX3N7HUre2aDi4EsJVKbGRTdl
	 ZnRpXV5gvVLvUv/KR2sXDvrf2DBsMleJMcO11PO0Emu550BBvJjY5mCDxlGSB4I1fy
	 6D6Hy0t61X5imk/4aRZ/L0mQPkprYJqIV3LnZ08o=
```
Damit der empfangende Mail-Server die Signatur verifizieren kann, muß er den Public Key erfragen können, weshalb dieser im Name-Server eingetragen werden muß. Als Hostname wird der oben in DKIM-Filter angegebene Selekor (20090917) angegeben, gefolgt von ._domainkey. Letzteres entspricht damit einer Sub-Domain.

Ein weiterer Eintrag sollte die "Signing Practices" zum Ausdruck bringen, z.B. daß davon auszugehen ist, daß Mails von dieser Domain grundsätzlich signiert sind. Auch dieser Eintrag gehört zur Sub-Domain _domainkey, wobei der Hostname fest _adsp heißen muß.
```
|Hostname                             |Typ|Inhalt|
|20090917._domainkey.mueller-family.de|TXT|v=DKIM1;k=rsa;p=MIG...QAB|
|_adsp._domainkey.mueller-family.de   |TXT|dkim=all
```
Hinter p= folgt der Public Key, der am besten mit folgedem Befehl fehlerfrei aus der vorhin erzeugten Datei public.key extrahiert wird:
```
grep -v -e "^-" public.key | tr -d "n"
```
Nachdem die DNS-Einträge erzeugt wurden, kann es einige Zeit dauern, bis die Änderungen sich auswirken. Mit folgenden Befehlen kann überprüft werden, ob die Einträge verfügbar sind (kann für andere Systeme erst mit zeitlichem Versatz so sein). Der Hostname muß dabei wie in den DNS-Einträgen konfiguriert angegeben werden.
```
host -t txt 20090917._domainkey.mueller-family.de
20090917._domainkey.mueller-family.de descriptive text "v=DKIM1;k=rsa;p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCzG89Fi3FJhWPxvEr9zOWniVO7Bkn7wx/S/9XuGylODwCaOgVf28/eBVO/+2HX9vwQGMRPa8Q" "a4eRxfRwlx5Faw581XAMtZz+MeOnG1L936TKL16aEJNG+7t6w9A5MLQKBfcZDX9pV31REMGviNSwYKnPT9jaIw6hgOlVg0Fbg1QIDAQAB"
host -t txt _adsp._domainkey.mueller-family.de
_adsp._domainkey.mueller-family.de descriptive text "dkim=all"
```
Jetzt fehlt nur noch ein finaler Test, ob empfangende Systeme die Mail verifizieren können. Dazu kann man eine Email an ```autorespond+dkim@dk.elandsys.com``` schicken und erhält dann eine automatische Antwort-Mail mit dem Verifizierungsstatus:
```
This is an automatic response.  Replies to this message will not generate
an automatic response.
Do not reply to this message except for reporting a problem.

The results are as follows:

DKIM Signature validation: pass
DKIM Author Domain Signing Practices: dkim=all

ADSP is not required for DKIM signature validation.
Information about DKIM is available at http://www.elandsys.com/resources/mail/dkim/opendkim.html
Information about ADSP is available at http://www.elandsys.com/resources/mail/dkim/opendkim.html

Information about dkim-milter is available at http://www.elandsys.com/resources/sendmail/dkim.html


Information about DomainKeys is available at http://www.elandsys.com/resources/sendmail/domainkeys.html


Original message:
Received: from smtprelay04.ispgateway.de (smtprelay04.ispgateway.de [80.67.31.38])
	by mx.elandsys.com (8.14.5/8.14.5) with ESMTP id u17CpvhV025359
	(version=TLSv1/SSLv3 cipher=DHE-RSA-AES256-SHA bits=256 verify=NO)
	for <autorespond+dkim@dk.elandsys.com>; Sun, 7 Feb 2016 04:52:04 -0800 (PST)
Authentication-Results: mx.elandsys.com; dkim=pass
	reason="1024-bit key; unprotected key"
	header.d=mueller-family.de header.i=@mueller-family.de
	header.b=ls0UFosp; dkim-adsp=pass
Received: from [185.103.192.200] (helo=server)
	by smtprelay04.ispgateway.de with esmtpa (Exim 4.84)
	(envelope-from <axel@mueller-family.de>)
	id 1aSOof-00044h-6Y
	for autorespond+dkim@dk.elandsys.com; Sun, 07 Feb 2016 13:51:49 +0100
Received: from [192.168.69.39] (tpw520 [192.168.69.39])
	by server (Postfix) with ESMTPSA id C80611416F5
	for <autorespond+dkim@dk.elandsys.com>; Sun,  7 Feb 2016 13:51:51 +0100 (CET)
DKIM-Filter: OpenDKIM Filter v2.9.1 server C80611416F5
DKIM-Signature: v=1; a=rsa-sha256; c=simple/simple; d=mueller-family.de;
	s=20090917; t=1454849511;
	bh=pZVAgUGLf9kNJOXwuWJaesXInGSukzQRD9YCUHrLS7k=;
	h=To:From:Subject:Date:From;
	b=ls0UFospA9Hs7e/WNTsvyP4lM5KI7uyxBH62tCMAHX3N7HUre2aDi4EsJVKbGRTdl
	 ZnRpXV5gvVLvUv/KR2sXDvrf2DBsMleJMcO11PO0Emu550BBvJjY5mCDxlGSB4I1fy
	 6D6Hy0t61X5imk/4aRZ/L0mQPkprYJqIV3LnZ08o=
To: autorespond+dkim@dk.elandsys.com
From: Axel Test <axel@mueller-family.de>
Subject: DKIM test
Message-ID: <56B73DE7.9000004@mueller-family.de>
Date: Sun, 7 Feb 2016 13:51:51 +0100
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:38.0) Gecko/20100101
 Thunderbird/38.5.1
MIME-Version: 1.0
Content-Type: text/plain; charset=utf-8; format=flowed
Content-Transfer-Encoding: 7bit
X-Df-Sender: b3V0Ym91bmRAYXZhbnV4LmRl

DKIM test
```
In ```/var/log/mail.log``` werden die Aktivitäten von ```opendkim``` protokolliert:
```
Feb  7 13:51:51 server opendkim[12690]: C80611416F5: DKIM-Signature field added (s=20090917, d=mueller-family.de)
```
Ansonsten gibt es auch eine ausführliche Beschreibung von [OpenDKIM mit Postfix](https://help.ubuntu.com/community/Postfix/DKIM) und unter http://www.cioby.ro/linux/configuring-opendkim-to-sign-postfix-emails.html.

## Fail2Ban
In ```/var/log/mail.log``` konnte ich erkennen, dass tagelang versucht wurd, meinen Mail-Server zu kompromitieren:
```
Feb 10 20:52:28 server postfix/smtpd[18815]: connect from unknown[193.189.117.148]
Feb 10 20:52:28 server postfix/smtpd[18815]: warning: unknown[193.189.117.148]: SASL LOGIN authentication failed: authentication failure
Feb 10 20:52:28 server postfix/smtpd[18815]: lost connection after AUTH from unknown[193.189.117.148]
Feb 10 20:52:28 server postfix/smtpd[18815]: disconnect from unknown[193.189.117.148]
Feb 10 20:57:17 server postfix/smtpd[19219]: connect from unknown[193.189.117.148]
Feb 10 20:57:18 server postfix/smtpd[19219]: warning: unknown[193.189.117.148]: SASL LOGIN authentication failed: authentication failure
Feb 10 20:57:18 server postfix/smtpd[19219]: lost connection after AUTH from unknown[193.189.117.148]
Feb 10 20:57:18 server postfix/smtpd[19219]: disconnect from unknown[193.189.117.148]
Feb 10 21:02:10 server postfix/smtpd[19232]: connect from unknown[193.189.117.148]
Feb 10 21:02:10 server postfix/smtpd[19232]: warning: unknown[193.189.117.148]: SASL LOGIN authentication failed: authentication failure
Feb 10 21:02:10 server postfix/smtpd[19232]: lost connection after AUTH from unknown[193.189.117.148]
Feb 10 21:02:10 server postfix/smtpd[19232]: disconnect from unknown[193.189.117.148]
```
Die Lösung bringt [Fail2Ban](http://www.fail2ban.org), das diverse Logfiles analysiert um wiederholte Login-Versuche zu erkennen und zu unterbinden. Es kann direkt aus den Ubuntu-Repositories installiert werden:
```
sudo apt-get install fail2ban
```
In ```/etc/fail2ban/jail.conf``` ist die SSH-Überwachung bereits aktiviert und ich musste lediglich die SASL-Überwachung zusätzlich aktivieren. Der Erfolg lies nicht lange auf sich warten:
```
2016-02-10 21:09:38,853 fail2ban.jail   : INFO   Jail 'ssh' started
2016-02-10 21:09:38,859 fail2ban.jail   : INFO   Jail 'sasl' started
2016-02-10 21:11:54,063 fail2ban.actions: WARNING [sasl] Ban 193.189.117.148
```

## Redmine
Für OpenSource-Projekte bieten die Projekt-Hoster (SourceForge, GoogleCode, ...) Issue-Tracking, Mailinglisten und Wikis an. Auf der Suche nach einer entsprechenden, kostenfreien Lösung bin ich auf ￼Redmine gestoßen. Technisch basiert es auf Ruby on Rails (Ruby = Programmiersprache, Rails = Web-Framework), weshalb für die Installation etwas Einarbeitung erforderlich ist.

[Redmine](http://www.redmine.org) benötigt eine Datenbank, wobei ich MySQL verwende.

### MySQL
MySQL ist in den Ubuntu-Repositories enthalten und kann dementsprechend einfach installiert werden:
```
sudo apt-get install mysql-server
```
Wenn schon ein RAID1 vorhanden ist, sollten die Datenbank-Dateien natürlich auch dort liegen. Damit die Datenbank-Dateien dorthin verschieben kann, muss man zunächst wissen, wo die Dateien  überhaupt liegen:
```
mysql> show variables like '%dir%';
+-----------------------------------------+----------------------------+
| Variable_name                           | Value                      |
+-----------------------------------------+----------------------------+
| basedir                                 | /usr                       |
| binlog_direct_non_transactional_updates | OFF                        |
| character_sets_dir                      | /usr/share/mysql/charsets/ |
| datadir                                 | /var/lib/mysql/            |
| innodb_data_home_dir                    |                            |
| innodb_log_group_home_dir               | ./                         |
| innodb_max_dirty_pages_pct              | 75                         |
| lc_messages_dir                         | /usr/share/mysql/          |
| plugin_dir                              | /usr/lib/mysql/plugin/     |
| slave_load_tmpdir                       | /tmp                       |
| tmpdir                                  | /tmp                       |
+-----------------------------------------+----------------------------+
11 rows in set (0.00 sec)
```
Vor dem Verschieben muss man natürlich den MySQL-Server stoppen:
```
sudo /etc/init.d/mysql stop
```
Man verschiebt also ```/var/lib/mysql``` in das RAID (bei mir ```/data```). Damit ```AppArmor``` dem MySQL-Prozess den Zugriff auf das RAID erlaubt, muss in ```/etc/apparmor.d/usr.sbin.mysqld``` das neue Verzeichnis  hinzugefügt werden:
```
/data/mysql/ r,
/data/mysql/** rwk,
```
Danach muss ```AppArmor``` neu gestartet werden, damit die geänderte Konfiguration wirksam wird:
```
sudo /etc/init.d/apparmor restart
```
Jetzt kann der MySQL-Server neu gestartet werden:
```
sudo /etc/init.d/mysql start
```
Den Zugriff auf die verschobenen Datenbank-Dateien kann man einfach prüfen:
```
mysql> show databases;
```
Jetzt kann die redmine-Datenbank erzeugt werden:
```
mysql --user=root --password=<mypassword>

mysql> CREATE DATABASE redmine CHARACTER SET utf8;
Query OK, 1 row affected (0.00 sec)

mysql> CREATE USER 'redmine'@'localhost' IDENTIFIED BY 'redmine';
Query OK, 0 rows affected (0.00 sec)

mysql> GRANT ALL PRIVILEGES ON redmine.* TO 'redmine'@'localhost';
Query OK, 0 rows affected (0.00 sec)

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| redmine            |
+--------------------+
4 rows in set (0.00 sec)
```
Von meiner alten Redmine-Installation habe ich einen Dump erzeugt mit:
```
mysqldump --user=root --password=<mypassword> redmine > /tmp/redmine.dump
```
Mit nachfolgendem Befehl kann man diesen Dump in die neue Redmine-Datenbank importieren:
```
mysql -u root -p redmine < /tmp/redmine.dump
```
Abschliessen kann man noch prüfen, dass die Tabellen beim Import angelegt wurden: 
```
mysql> use redmine;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
mysql> show tables;
+-------------------------------------+
| Tables_in_redmine                   |
+-------------------------------------+
| attachments                         |
| auth_sources                        |
| boards                              |
| changes                             |
| changesets                          |
| changesets_issues                   |
| comments                            |
| custom_fields                       |
| custom_fields_projects              |
| custom_fields_trackers              |
| custom_values                       |
| documents                           |
| enabled_modules                     |
| enumerations                        |
| groups_users                        |
| issue_categories                    |
| issue_relations                     |
| issue_statuses                      |
| issues                              |
| journal_details                     |
| journals                            |
| member_roles                        |
| members                             |
| messages                            |
| news                                |
| open_id_authentication_associations |
| open_id_authentication_nonces       |
| projects                            |
| projects_trackers                   |
| queries                             |
| repositories                        |
| roles                               |
| schema_migrations                   |
| settings                            |
| time_entries                        |
| tokens                              |
| trackers                            |
| user_preferences                    |
| users                               |
| versions                            |
| watchers                            |
| wiki_content_versions               |
| wiki_contents                       |
| wiki_pages                          |
| wiki_redirects                      |
| wikis                               |
| workflows                           |
+-------------------------------------+
47 rows in set (0.01 sec)
```
Damit MySQL beim Systemstart automatisch gestartet wird, muß die Verlinkung mit den Runlevels erfolgen:
```
sudo update-rc.d mysql defaults
```

### Redmine
Zu Migration meiner Installation von Redmine-1.10 habe ich mich an die [Upgrade-Anleitung](http://www.redmine.org/projects/redmine/wiki/RedmineUpgrade) gehalten, wobei einige Stolperstellen zu lösen waren:

Die Installation von Ruby und den MySQL-Client-Sourcen sowie ImageMagick samt Sourcen geht am einfachsten mittels
```
sudo apt-get install ruby-full libmysqlclient-dev libmagickwand-dev imagemagick
```
Der Versuch, die für Redmine erforderlichen GEMs zu installieren schlägt leider fehl:
```
sudo /usr/share/redmine# bin/bundle install --without development test
/usr/lib/ruby/1.9.1/rubygems.rb:308:in `bin_path': can't find gem bundler (>= 0) (Gem::GemNotFoundException)
        from bin/bundle:3:in `<main>'
```
Einem [Hinweis](https://github.com/locomotivecms/documentation/issues/156) folgend habe ich zunächst das ```bundler``` GEM installiert:
```
gem install bundler
Fetching: bundler-1.11.2.gem (100%)
Successfully installed bundler-1.11.2
1 gem installed
Installing ri documentation for bundler-1.11.2...
Installing RDoc documentation for bundler-1.11.2...
```

Danach lässt sich die Installation erfolgreich ausführen:
```
/usr/share/redmine$ bin/bundle install --without development test     
Fetching gem metadata from https://rubygems.org/...........
Fetching version metadata from https://rubygems.org/...
Fetching dependency metadata from https://rubygems.org/..
Resolving dependencies......................................................
Rubygems 1.8.23 is not threadsafe, so your gems will be installed one at a time. Upgrade to Rubygems 2.1.0 or higher to enable parallel gem installation.
Using rake 10.5.0
...
Bundle complete! 28 Gemfile dependencies, 53 gems now installed.
Gems in the groups development and test were not installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
```
Jetzt sollte der Redmine startbar sein (-b, damit Verbindungen nicht nur an localhost angenommen werden):
```
sudo bin/bundle exec rails server webrick -e production -b 0.0.0.0
```
Damit Redmine beim Systemstart gestartet werden kann, ist ein Runlevel-Script erforderlich:
```
#!/bin/sh

### BEGIN INIT INFO
# Provides:          redmine
# Required-Start:    $remote_fs $syslog $mysql
# Required-Stop:     $remote_fs $syslog $mysql
# Should-Start:      $remote_fs $syslog $mysql
# Should-Stop:       $remote_fs $syslog $mysql
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Start and stop redmine
# Description:       Redmine project management web application
### END INIT INFO

PATH=/sbin:/bin:/usr/sbin:/usr/bin

REDMINE_DIR=/usr/share/redmine
REDMINE_USER=redmine
RUBY=/usr/bin/ruby
RUBY_OPTIONS="bin/rails server webrick -e production -b 0.0.0.0"
RUN_DIR=/var/run/redmine

test -f /etc/default/redmine && . /etc/default/redmine

. /lib/lsb/init-functions

case "$1" in
    start)
        log_daemon_msg "Starting redmine..."

        modprobe capability >/dev/null 2>&1 || true

        # dirs under /var/run can go away on reboots.
        mkdir -p $RUN_DIR
        chmod 775 $RUN_DIR
        chown redmine:redmine $RUN_DIR >/dev/null 2>&1 || true

        if [ ! -x $REDMINE_BIN ]; then
            log_action_msg "$REDMINE_BIN binary missing - not starting"
            log_end_msg 1
            exit 1
        fi

        if start-stop-daemon --start --oknodo --quiet --background --pidfile $RUN_DIR/redmine.pid \
                --make-pidfile --chuid=$REDMINE_USER --chdir=$REDMINE_DIR --exec $RUBY -- $RUBY_OPTIONS ; then
            log_end_msg 0
        else
            log_end_msg 1
        fi
    ;;

    stop)
        log_daemon_msg "Stopping redmine..."

        start-stop-daemon --stop --oknodo --quiet --signal 9 --pidfile $RUN_DIR/redmine.pid
        log_end_msg $?
        rm -f $PIDFILE
    ;;

    restart)
        $0 stop
        sleep 2
        $0 start
    ;;

    *)
        log_action_msg "Usage: /etc/init.d/redmine {start|stop|restart}"
        exit 1
    ;;
esac

exit 0
```
Damit Redmine beim Systemstart automatisch gestartet wird, muß die Verlinkung mit den Runlevels erfolgen:
```
sudo update-rc.d redmine defaults
```
#### Projekt-Seite als Startseite
Solange man mit Redmine nur ein einziges Projekt verwaltet, ist es sinnvoll, die Projektseite als Startseite festzulegen. Dazu ist in ```config/routes.rb``` die ```root```-Zeile anzupassen:
```
#  root :to => 'welcome#index', :as => 'home'
  root :controller => 'projects', :action => 'show', :id => 'androflight', :as => 'home'
```
Diese Lösung habe ich gefunden auf https://www.redmine.org/boards/2/topics/32811 .
#### Hinzufügen des Logos hinter der Überschrift
In ```app/views/layouts/base.html.erb``` diese Code
```
<h1><%= page_header_title %></h1>
```
ersetzen durch:
```
    <table>
        <tr>
            <td valign="middle"><h1><%= page_header_title %></h1></td>
            <td valign="middle"><a href="http://commons.wikimedia.org/wiki/File:Attitude_indicator_level_flight.svg"><img src="/images/attitude_indicator_level_flight.png"/></td>
        </tr>
    </table>

```

#### Ersetzen des Fav-Icons
Ersetzen der Datei ```public/favicon.ico```.

#### Verschieben des _Issue tracking_-Blocks von der linken auf die rechte Seite
Dazu muss der entsprechende Blocking in ```app/views/projects/show.html.erb``` aus dem DIV ```splitcontentleft``` in den DIV ```splitcontentright``` verschoben werden.

## Vi
Kommentare werden in _vi_ standardmäßig dunkelblau dargestellt, was auf schwarzem Hintergrund fast unlesbar ist.
Abhilfe schafft das Anlegen der Datei ```~/.vimrc``` mit dem Inhalt:
```
set background=dark
```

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

## Logitech Media Server
Für die Squeezeboxen im Haus wird der [Logitech Media Server](http://www.mysqueezebox.com) benötigt.
Dieser kann nicht aus den Ubuntu-Repositories installiert werden, sondern muss von [heruntergeladen](http://www.mysqueezebox.com/download) werden.

Der Logitech Media Server bringt einen eigenen MySQL-Server mit. Das kann problematisch für andere Anwendungen sein (z.B. Redmine), die zum normalen MySQL-Server connecten wollen:
```
Mysql2::Error (Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)):
```
In diesem Fall hilft es schon, wenn man den Logitech Media Server nach dem MySQL-Server und der betreffenden Anwendung (z.B. Redmine) startet. Wen diese zu den Runleveln mit 20 verlinkt sind, wählt man einfach für ```logitechmediaserver``` eine höhere Zahl (z.B. 30):
```
sudo update-rc.d logitechmediaserver defaults 30
```
Die Favoriten einer alten Server-Installation lassen sich übernehmen, wenn man zunächst prüft, auf welches Verzeichnis der Parameter ```prefsdir``` zeigt:
```
$ ps waux|grep squeezeboxserver
squeeze+  1133  0.0  0.0  17968  1540 ?        S    09:03   0:00 /bin/bash /usr/sbin/squeezeboxserver_safe /usr/sbin/squeezeboxserver --prefsdir /var/lib/squeezeboxserver/prefs --logdir /var/log/squeezeboxserver/ --cachedir /var/lib/squeezeboxserver/cache --charset=utf8
squeeze+  1138  0.1  1.7 255184 138312 ?       S    09:03   0:21 /usr/bin/perl /usr/sbin/squeezeboxserver --prefsdir /var/lib/squeezeboxserver/prefs --logdir /var/log/squeezeboxserver/ --cachedir /var/lib/squeezeboxserver/cache --charset=utf8 --norestart
axel     12737  0.0  0.0  11716   888 pts/2    S+   14:28   0:00 grep --color=auto squeezeboxserver
```
Hier ist es das Verzeichnis ```/var/lib/squeezeboxserver/prefs```. In diesem befindet sich die Datei ```favorites.opml``` in der die Favoriten gespeichert sind.

