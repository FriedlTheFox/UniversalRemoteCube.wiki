# Grundeinstellungen

## Image vorbereiten
[Anleitung](https://www.raspberrypi.org/documentation/installation/installing-images/) für "RASPBIAN JESSIE LITE Minimal image based on Debian Jessie", da wir ohne Desktop arbeiten wollen.

Aktuelle Version: `2017-01-11-raspbian-jessie-lite.img`

## SSH aktivieren

Datei 'ssh' auf boot Partion anlegen damit SSH aktiviert ist
- username: pi
- password: raspberry

## Home Ordner
Ordnern lokal mounten mit dem Befehl:
`sshfs pi@raspberrypi:/home/pi /home/$USER/Projekte/RaspberryHomeMount/`
