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

## User umbenennen
User umbenennen:
```bash
sudo usermod -l $NEW_NAME $OLD_NAME
```
Home umziehen:
```bash
sudo usermod -d /home/$NEW_NAME -m $NEW_NAME
```
Gruppe umbenennen:
```bash
sudo groupmod -n $NEW_NAME $OLD_NAME
```
**Bei Bedarf** User UID ändern:
```bash
sudo usermod -u $UID $NEW_NAME
```
**Quelle:** [Serverlab.ca](https://www.serverlab.ca/tutorials/linux/administration-linux/how-to-rename-linux-users-and-their-home-directory/) :gb:
