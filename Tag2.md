# 2. Tag - VHS Technikschule raspberry pi Kurs

# A. Widerholung

+ NOOBS
+ raspian
+ raspi-config
+ Software Pakete

# 5. Verbindung mit dem raspberry pi aufbauen

## 5.1 Setup 1 - Direkter Betrieb

Im direkten Betrieb wird die gesamte Hardware an den raspi angeschlossen. Das sind

+ die USB Tastatur
+ die USB Maus
+ per HDMI Kabel ein Bildschirm
+ das Netzwerk-Kabel
+ die Stromversorgung via Mikro-USB

Alle Aktionen werden direkt auf dieser Hardware eingetibbt oder mit der Maus ausgelöst. Die Ausgabe wird ebenfalls von der Grafikeinheit des raspi erzeugt und auf dem Bildschirm dargestellt.

Das sieht folgendermaßen aus
![Direkter Betrieb Setup1](https://github.com/maBurger/raspiKurs/wiki/assets/raspiSetup1.png "Optional title")

## 5.2 Setup 2 - Netzwerk Betrieb

### 5.2.0 Grundsätzliches

Im Netzwerkbertieb brauchen wir nicht so viel Hardware direkt am raspi anzuschliessen. Was hierbei notwendig ist

+ das Netzwerk-Kabel, ganz wichtig ansonsten kannst Du Deinen raspi nicht anrufen
+ die Stromversorgung via Mikro-USB

In diesem Modus werden deine Eingaben (per Maus und Tastur) von einem anderen Rechner zum Beispiel Deinem Laptop aus gemacht und über das Netzwerk an den raspi gesendet.

Das sieht dann so aus
![Netzwerk Betrieb Setup2](https://github.com/maBurger/raspiKurs/wiki/assets/raspiSetup2.png "Optional title")

### 5.2.1 Kleine Netzwerkkunde

**IP Adresse** die Hausnummer des raspberry
Jeder Rechner der Teil eines Netzwerk ist hat eine IP Adresse. Darüber kann er angesprochen werden. Dies ist zum Beispiel eine IP Adresse

    192.168.178.58

**Wie kann ich meine IP Adresse finden**

Dazu gibt es Hilfsprogramme, die standardmäßig installiert sind. Auf der Kommandozeile eingeben:

    ifconfig
    eth0      Link encap:Ethernet  Hardware Adresse b8:27:eb:b9:c8:fc  
          UP BROADCAST MULTICAST  MTU:1500  Metrik:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          Kollisionen:0 Sendewarteschlangenlänge:1000 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
    lo        Link encap:Lokale Schleife  
          inet Adresse:127.0.0.1  Maske:255.0.0.0
          UP LOOPBACK RUNNING  MTU:65536  Metrik:1
          RX packets:19266 errors:0 dropped:0 overruns:0 frame:0
          TX packets:19266 errors:0 dropped:0 overruns:0 carrier:0
          Kollisionen:0 Sendewarteschlangenlänge:0 
          RX bytes:166738436 (159.0 MiB)  TX bytes:166738436 (159.0 MiB)
    wlan0     Link encap:Ethernet  Hardware Adresse 7c:dd:90:5d:55:a1  
          inet Adresse:192.168.178.58  Bcast:192.168.178.255  Maske:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metrik:1
          RX packets:7709 errors:0 dropped:0 overruns:0 frame:0
          TX packets:3814 errors:0 dropped:0 overruns:0 carrier:0
          Kollisionen:0 Sendewarteschlangenlänge:1000 
          RX bytes:761492 (743.6 KiB)  TX bytes:3825110 (3.6 MiB)

**Was ist die Hardware Adresse --> MAC Adresse**

Diese Adresse ist weltweit für jedes Netzwerk Gerät eindeutig und wird schon vom Hersteller des Chips festgelegt.

    Hardware Adresse b8:27:eb:b9:c8:fc

**Was sagt mir die Maske?**
Die Maske macht deutlich wie groß das Netzwerk ist. ...

**Kann ich die IP Adresse von anderen Rechnern herausfinden?**

Ja klar das geht. Wir können z.B. herausfinden welche IP Adresse der Webserver von mincraft hat.

1. synaptic starten
2. nslookup suchen
3. nslookup packet installieren
4. nslookup verwenden

![nslookup result](https://github.com/maBurger/raspiKurs/wiki/assets/nslookup.png "Optional title")

Kann ich den anderen Rechner erreichen? Ich klopfe quasi an die Haustür des anderen Rechners:

    pi@raspberrypi ~ $ ping mincraft.net
    PING mincraft.net (66.228.63.51) 56(84) bytes of data.
    64 bytes from nb-66-228-63-51.atlanta.nodebalancer.linode.com (66.228.63.51): icmp_req=1 ttl=53 time=119 ms
    64 bytes from nb-66-228-63-51.atlanta.nodebalancer.linode.com (66.228.63.51): icmp_req=2 ttl=53 time=118 ms
    64 bytes from nb-66-228-63-51.atlanta.nodebalancer.linode.com (66.228.63.51): icmp_req=3 ttl=53 time=118 ms
    64 bytes from nb-66-228-63-51.atlanta.nodebalancer.linode.com (66.228.63.51): icmp_req=4 ttl=53 time=118 ms
    64 bytes from nb-66-228-63-51.atlanta.nodebalancer.linode.com (66.228.63.51): icmp_req=5 ttl=53 time=118 ms

    --- mincraft.net ping statistics ---
    5 packets transmitted, 5 received, 0% packet loss, time 4005ms
    rtt min/avg/max/mdev = 118.532/118.879/119.582/0.428 ms

### 5.2.2 ssh Verbindung aufbauen

**Vorbereitung**

Auf dem raspberry fernen Recher ( von hier aus möchtest Du den raspi fernsteuern) muss eine zusätzliche Software installiert werden.

**mobaxterm** bietet uns alles was wir brauchen:
http://mobaxterm.mobatek.net/
Download --> Home Edition

.....

### 5.2.3 x-Windows Server

    export DISPLAY=192.168.178.32:0

Dann werden die Fenster auf dem anderen Rechner dargestellt. Das funktioniert über das mobaxterm Programm. Mit anderen SSH Programmen kann man sich die Fenster nicht auf den Windows PC holen!

### 5.2.4 Remote Desktop

**Vorbereitung**
Notwendige Software installieren. Dies ist das Paket **xrdp**

    sudo apt-get install xrdp

Die Installation wir durch die Meldung, dass der Remote Desktop Protocol server gestartet wird beendet:

![xrdp Installation](https://github.com/maBurger/raspiKurs/wiki/assets/xrdpPaket.PNG "Optional title")

Damit kann der raspberry pi schon von Windows aus gesteuert werden.

**Windows Remote Desktop Verbindung**

1. In der Sucheingabe unter Start "Remotedesktopverbindung" eingeben und das gefundene Progeramm durch doppelklick starten.
2. Im Fenster die IP-Adresse eures raspi eingeben
![Remote Desktop Verbindung starten](https://github.com/maBurger/raspiKurs/wiki/assets/RemoteDesktop.PNG "Optional title")
3. Weil der raspi sich nicht genau so meldan kann, wie es Windows braucht kommt ein Warnhinweis, den wir bestätigen können
![Server Authentifizierung](https://github.com/maBurger/raspiKurs/wiki/assets/RemoteIdentity.PNG "Optional title")
4. Jetzt kommt schon das erste Fenster vom raspi, das Einloggen.
Benutzer: pi
Passwort: euer passwort
![Einloggen](https://github.com/maBurger/raspiKurs/wiki/assets/RemoteLogin.PNG "Optional title")
5. Nach kurzer Arbeit des raspi können wir auch schon das Fenster sehen und ganz normal arbeit.

Zum Trennen der Verbindung auf dem raspberry

    Shutdown --> Logout

wählen.

## 5.3 Wichtige Linux Befehle für Netzwerk

ifconfig

ping

pstree

ps -xa

top

kill -9

