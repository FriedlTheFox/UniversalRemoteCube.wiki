# Kleine Sammlung von hilfreichen Linux Befehlen

## Linux

**Ctrl + R** --> Suche nach genutzten Befehlen

**Ctrl + C** --> Abbruch des aktuellen Programms


## file system

Datei ausführbar machen
```
sudo chmod +x <filename>
```
Datei ausführen
```
./<filename>
```


## git

Repository erstmalig vom Server holen
```
git clone <url>
```

Änderungen vorschlagen
```
git add -A   # all (new, modified, deleted)
git add .    # only new files and changes
git add -u   # only changes and deleted files
git add <filename>
```

Änderungen lokal einbringen

Hinweis: Einmalig vorher den Nutzer setzen
```
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```
```
git commit -m "<CommitMessage>"
```

Änderungen auf den Server übertragen
```
git push origin master
```

Lokales Repository aktualisieren
```
git pull origin master
```

Logdaten anzeigen
```
git log
```

Farbige Ausgabe aktivieren
```
git config color.ui true
```