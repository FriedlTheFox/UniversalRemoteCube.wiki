# Raspian auf SD installieren 
https://www.raspberrypi.org/documentation/installation/installing-images/linux.md

# Datei 'ssh' auf boot Partion anlegen damit SSH aktiviert ist
username: pi
password: raspberry

# Pi Home Ordner lokal mounten
sshfs pi@raspberrypi:/home/pi /home/$USER/Projekte/RaspberryHomeMount/
