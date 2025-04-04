Hier sammele ich verschiedene Tipps & Tricks, über die ich stolpere und die keine eigene Seite brauchen.

## Flatpak hakt bei laden der Updates
Das sollte den Cache von Flatpak resetten und dann sollte es flüssig laufen.
```bash
rm -fr /var/cache/PackageKit/*
pkcon refresh force
flatpak update --appstream
```
## Datei-Duplikate finden & löschen
Dafür habe ich 3 Tools gefunden. Alle sind Terminal-basiert & in den Repos:
1. Rdfind
2. Fdupes
3. FSlint

Letzteres soll sogar eine GUI haben, habe ich aber nie ausprobiert.
