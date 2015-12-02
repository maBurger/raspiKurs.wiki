# Multi Media Center auf dem Raspberry

## Was ist ein Multi Media Center

## Welche Multi Media Center gibt es und was sind die unterschiede?

Folgende Multi Media Center können auf dem raspbi eingesetzt werden und basieren alle auf dem Media Center **XBMC** oder neuer Name **Kodi**

+ [XBian][XBian]
+ [OSMC][OSMC]
+ [OpenElec][OpenElec]
+ [Kodi][Kodi]

Das sind alles Distributionen, d.h. es sind komplette Betriebssysteme wie das, welches wir installiert haben --> rasbian (siehe Tag1). Diese Betreibssysteme sind jedoch dahingehend optimiert, dass nur die Funktionen im Betriebssystem enthalten sind, die für den Medianserver auch wirklich benötigt werden. Alle anderen Funktionen und Dienste sind nur im Weg und verbrauchen Prozessorzeit.

Diese Distributionen starten direkt in die Oberfläche von Kodi ohne dass man irgendwelche anderen Programme laufen lassen kann.

Diese Distributionen sind in **NOOBS** enthalten und können über den beschriebenen Weg installiert werden (siehe Tag1).

Diese Distributionen empfehlen sich, wenn man wirklich nur ein Multi Media Center auf dem Raspberry laufen lassen möchte. Sie sind dafür optimiert.

Wir arbeiten mit dem selben Multi Media Center --> **Kodi** und installieren es auf den raspberry.
Mehr Information findest Du im [Kodi Wiki][KodiWiki]

## Kodi Installation

Wir haben Glück, das Multi Media Center **Kodi** ist in unseren Paketquellen schon enthalten. D.h. wir können über apt-get oder synaptic die Installation vornehmen.

    sudo apt-get update
    sudo apt-get install kodi

Und schon fertig.

## Kodi add-Ons

Wir können auch zusätzliche add-ons installieren. Welche es gibt sehen wir wenn wir das Paketmanagement durchsuchen:

    sudo apt-cache search kodi

## Kodi erster Start und Konfiguration

+ Sprache und Ländereinstellung
+ Hardware Einstellungen
+ Skin
+ ...

## Externe Festplatte anschließen

An den raspberry können ganz einfach externe USB Festplatten angeschlossen werden. Im Normalfall einfach in den USB einstecken und das rasbian findet die Festplatte und stellt sie im Ordnerbaum bereit.

Inhalte von der externen Festplatte können jetzt in Kodi integriert werden.

## Fernsteuerung über das Netzwerk

### Apps

Es sollte ganz einfach sein Kodi über eine Handy App (apple oder android) fern zu steuern. Die richtige App gesucht und bei laufendem Kodi verbunden.

Hier muss man darauf achten, dass die IP Adresse und der Port übereinstimmt. Wenn man in den Einstellungen nichts am Port ändert sollte es automatisch funktionieren.

### Web Schnittstelle

Es geht auch über einen anderen Rechner mit dem Internet Browser.
Im Internet Browser 

    http://ip-addresse_Kodi:8080

Von dort können die unterschiedlichen Funktionen gesteuert werden.

### Fernbedienung

Das geht über das Modul **LIRC**. Natürlich muss man auch noch Hardware auf dem raspbi installieren.

## UPnP

**UPnP** Universel Plug and Play
Es sind mehrere standardisierte Netzwerkprotokolle um unterschiedliche Geräte miteinander zu verbinden. Es kann sich über UPnP zum Beispiel Dein Fernseher mit Kodi verbinden.

siehe auch **DLNA** Digital Living Network Alliance. Das kann man auf allen neuen Fernsehern oder auch auf den Smartphones lesen. Damit ist es möglich mit allen diesen Geräten eine Verbindung herzustellen.


[XBian]: http://www.xbian.org/
[OSMC]: https://osmc.tv/
[OpenElec]: http://openelec.tv/
[Kodi]: http://kodi.tv/
[Kodi_Install]: http://kodi.wiki/view/HOW-TO:Install_Kodi_on_Raspberry_Pi
[KodiWiki]: http://kodi.wiki/view/Main_Page