Hier habe ich einige Aktualisierung zu [Server mit Ubuntu 14.04 LTS](https://github.com/camueller/cv/wiki/Server-mit-Ubuntu-14.04-LTS) dokumentiert.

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

# Log to syslog
Syslog                  yes
SyslogSuccess           Yes
LogWhy                  Yes
# Required to use local socket with MTAs that access the socket as a non-
# privileged user (e.g. Postfix)
UMask                   007

# Sign for example.com with key in /etc/dkimkeys/dkim.key using
# selector '2007' (e.g. 2007._domainkey.example.com)
#Domain                 example.com
Domain                  mueller-family.de,avanux.de
#KeyFile                /etc/dkimkeys/dkim.key
KeyFile                 /etc/mail/dkim.key
#Selector               2007
Selector                20090917

# Commonly-used options; the commented-out versions show the defaults.
#Canonicalization       simple
#Mode                   sv
#SubDomains             no
InternalHosts           /etc/mail/dkim.internalhosts
AutoRestart             yes
Background              yes
Canonicalization        simple
DNSTimeout              5
Mode                    sv
SignatureAlgorithm      rsa-sha256
SubDomains              no
SoftwareHeader          yes

# Socket smtp://localhost
#
# ##  Socket socketspec
# ##
# ##  Names the socket where this filter should listen for milter connections
# ##  from the MTA.  Required.  Should be in one of these forms:
# ##
# ##  inet:port@address           to listen on a specific interface
# ##  inet:port                   to listen on all interfaces
# ##  local:/path/to/socket       to listen on a UNIX domain socket
#
#Socket                  inet:8892@localhost
Socket                  local:/var/spool/postfix/var/run/opendkim/opendkim.sock

##  PidFile filename
###      default (none)
###
###  Name of the file where the filter should write its pid before beginning
###  normal operations.
#
PidFile               /run/opendkim/opendkim.pid

# Always oversign From (sign using actual From and a null From to prevent
# malicious signatures header fields (From and/or others) between the signer
# and the verifier.  From is oversigned by default in the Debian pacakge
# because it is often the identity key used by reputation systems and thus
# somewhat security sensitive.
OversignHeaders         From

##  TrustAnchorFile filename
##      default (none)
##
## Specifies a file from which trust anchor data should be read when doing
## DNS queries and applying the DNSSEC protocol.  See the Unbound documentation
## at http://unbound.net for the expected format of this file.

TrustAnchorFile       /usr/share/dns/root.key

##  Userid userid
###      default (none)
###
###  Change to user "userid" before starting normal operation?  May include
###  a group ID as well, separated from the userid by a colon.
#
UserID                opendkim
```
Hinweise zu den Parametern:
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
sudo chmod 770 /var/spool/postfix/var/run/opendkim/opendkim.sock
```
Für DKIM muss ```/etc/postfix/main.cf``` noch um folgende Zeilen ergänzt werden:
```
# Enable milter for OpenDKIM
milter_protocol = 6
milter_default_action = accept
smtpd_milters = unix:var/run/opendkim/opendkim.sock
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
Jetzt fehlt nur noch ein finaler Test, ob empfangende Systeme die Mail verifizieren können. 
Dazu kann man auf [DKIM Validator](https://dkimvalidator.com/) gehen, an die dort in diesem Moment generierte Email-Adresse eine Email senden und sich kurze Zeit später das Ergebnis ansehen.
```
Message contains this DKIM Signature:
DKIM-Filter: OpenDKIM Filter v2.11.0 server 315E113ED07
DKIM-Signature: v=1; a=rsa-sha256; c=simple/simple; d=mueller-family.de;
	s=20090917; t=1641485575;
	bh=eJuUnCTPtOzo2ZDZ7ZHJIYvxnzt3Y8xTLfV5inPEMM8=;
	h=To:From:Subject:Date:From;
	b=es1jZAet5wmVglIcZCb3sx1cXqJ4CeqOeC6Tqge8d6eNNE05oovCSKL695cR1mhRS
	 ceHYGRQzlYj1N9DOAy29tw4RDJChOAk6MxGShS6E44zAB0u7aprmN7ioRsYEtufBTy
	 8EFQDk4LZFHtp0+11Umz8TJW+I60jY779Bvk3kOw=


Signature Information:
v= Version:         1
a= Algorithm:       rsa-sha256
c= Method:          simple/simple
d= Domain:          mueller-family.de
s= Selector:        20090917
q= Protocol:        
bh=                 eJuUnCTPtOzo2ZDZ7ZHJIYvxnzt3Y8xTLfV5inPEMM8=
h= Signed Headers:  To:From:Subject:Date:From
b= Data:            es1jZAet5wmVglIcZCb3sx1cXqJ4CeqOeC6Tqge8d6eNNE05oovCSKL695cR1mhRS
	 ceHYGRQzlYj1N9DOAy29tw4RDJChOAk6MxGShS6E44zAB0u7aprmN7ioRsYEtufBTy
	 8EFQDk4LZFHtp0+11Umz8TJW+I60jY779Bvk3kOw=
Public Key DNS Lookup

Building DNS Query for 20090917._domainkey.mueller-family.de
Retrieved this publickey from DNS: v=DKIM1;k=rsa;p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCzG89Fi3FJhWPxvEr9zOWniVO7Bkn7wx/S/9XuGylODwCaOgVf28/eBVO/+2HX9vwQGMRPa8Qa4eRxfRwlx5Faw581XAMtZz+MeOnG1L936TKL16aEJNG+7t6w9A5MLQKBfcZDX9pV31REMGviNSwYKnPT9jaIw6hgOlVg0Fbg1QIDAQAB
Validating Signature

result = pass
```

In ```/var/log/mail.log``` werden die Aktivitäten von ```opendkim``` protokolliert:
```
Feb  7 13:51:51 server opendkim[12690]: C80611416F5: DKIM-Signature field added (s=20090917, d=mueller-family.de)
```
Ansonsten gibt es auch eine ausführliche Beschreibung von [OpenDKIM mit Postfix](https://help.ubuntu.com/community/Postfix/DKIM) und unter http://www.cioby.ro/linux/configuring-opendkim-to-sign-postfix-emails.html.

### DMARC
Um zu verhindern, dass die Email-Adressen der eigenen Domains für SPAM missbraucht werden, kann zusätzlich zu DKIM auch DMARC verwendet werden.

Zur Erzeugung eines gültigen `DMARC`-Records kann man den [DMARC Record Generator](https://easydmarc.com/tools/dmarc-record-generator) verwenden. Folgenden Record habe ich damit erzeugt:
```
v=DMARC1;p=reject;sp=none;pct=100;rua=mailto:info@mueller-family.de;ri=86400
```

Wie auch bei DKIM wird dieser Record im DNS hinterlegt:
```
|Hostname                   |Typ|Inhalt|
|_dmarc.mueller-family.de   |TXT|v=DMARC1;p=reject;sp=none;pct=100;rua=mailto:info@mueller-family.de;ri=86400
```

Es kann einige Zeit dauern, bis der Eintrag auf allen DNS dieser Welt angekommen ist, aber danach kann man das [http://mxtoolbox.com/DMARC.aspx](http://mxtoolbox.com/DMARC.aspx) verwenden, um die Gültigkeit des DMARC-Eintrages zu prüfen.
