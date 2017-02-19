# Infrarot Modul

## Aufgaben

- Signale empfangen
- Signalinformationen speichern und verwalten
- Signale senden

## LIRC Bibliothek einrichten

Das bash Skript setup.sh arbeitet folgende Schritte ab:
- /etc/modules erweitern
- /etc/lirc/hardware.conf ersetzen
- /boot/config.txt anpassen

Skript wenn benötigt manuell ausführen:

#```~/Projekte/UniversalRemoteCube/lib/infrared/scripts $ sudo ./setup.sh```

## Empfangseinheit

Aktuell wird ein TSOP4838 verwendet und wiefolgt verdrahtet:
[Bild]

### Testen des Aufbaus

#```~/Projekte/UniversalRemoteCube/lib/infrared/scripts $ sudo ./irrecord_test.sh```
[Bild]

### Konfiguration für Fernbedieung erstellen

#```~/Projekte/UniversalRemoteCube/lib/infrared/scripts $ sudo ./irrecord.sh```

#```
# Please make this file available to others
# by sending it to <lirc@bartelmus.de>
#
# this config file was automatically generated
# using lirc-0.9.0-pre1(default) on Sun Feb 19 17:22:14 2017
#
# contributed by
#
# brand:                       /root/lircd.conf
# model no. of remote control:
# devices being controlled by this remote:
#
begin remote

  name rgb
  bits           16
  flags SPACE_ENC|CONST_LENGTH
  eps            30
  aeps          100

  header       8999  4430
  one           599  1632
  zero          599   518
  ptrail        594
  repeat       9003  2203
  pre_data_bits   16
  pre_data       0x807F
  gap          107341
  toggle_bit_mask 0x0

      begin codes
          KEY_1                    0xE11E
          KEY_0                    0x619E
      end codes

end remote
```


## Sendeeinheit

#```~/Projekte/UniversalRemoteCube/lib/infrared/scripts $ sudo ./irsend_test.sh```
[Bild]

## LIRC Bibliothek & Python

Für den RPi 2 ist folgende Einstellung notwendig:

## Probleme und aktuelle Lösungen
1. Modul lirc kann nicht gefunden werden --> reboot
2. Modul lirc ist busy --> reboot

## Quellen

- [RASPBERRY PI FERNBEDIENUNG: INFRAROT STEUERUNG EINRICHTEN](https://tutorials-raspberrypi.de/raspberry-pi-fernbedienung-infrarot-steuerung-lirc/)
