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

1. Repository erstmalig vom Server holen
```
git clone <url>
```

2. Änderungen vorschlagen
```
git add -A   # all (new, modified, deleted)
git add .    # only new files and changes
git add -u   # only changes and deleted files
git add <filename>
```

3. Änderungen lokal einbringen
```
git commit -m "<CommitMessage>"
```

4. Änderungen auf den Server übertragen
```
git push origin master
```

5. Lokales Repository aktualisieren
```
git pull origin master
```

6. Logdaten anzeigen
```
git log
```

Farbige Ausgabe aktivieren
```
git config color.ui true
```