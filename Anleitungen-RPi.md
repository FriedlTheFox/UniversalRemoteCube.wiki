# Grundeinstellungen

## Image vorbereiten
[Anleitung](https://www.raspberrypi.org/documentation/installation/installing-images/) für "RASPBIAN JESSIE LITE Minimal image based on Debian Jessie", da wir ohne Desktop arbeiten wollen.

Aktuelle Version: `2017-01-11-raspbian-jessie-lite.img`

## SSH aktivieren

Anleitung [hier](https://tutorials-raspberrypi.de/raspberry-pi-ssh-windows-zugriff-putty/) gefunden.

1. SD Karte mit installiertem Raspbian in den Cardreader und im "boot" Verzeichnis eine leere Datei "ssh" ohne Dateiendung anlegen. So wird der SSH Zugriff automatisch aktiviert.

2. Alternativ: mit Tastatur und HDMI Kabel verbinden und einloggen. Kommando `sudo raspi-config` aufrufen und SSH aktivieren. Danach neustarten. Fertig!

Zugangsdaten `username: pi; password: raspberry`

**FRAGE:** Wie bekomme ich den RPi ins Netzwerk? 

## Home Ordner
Ordnern lokal mounten mit dem Befehl:
`sshfs pi@raspberrypi:/home/pi /home/$USER/Projekte/RaspberryHomeMount/`

**FRAGE:** Ist das eine Alternative zu samba? Was ist besser?