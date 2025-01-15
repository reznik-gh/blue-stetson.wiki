## Allgemeines
`rpm-ostree` ist für die Verwaltung in ganz genereller Form zuständig: System updaten, Software installieren, Software entfernen, Änderungen rückgängig machen...
Auch wenn ich die Bedienung hier aufschreibe, soll die Zukunft sein, dass der durchschnittliche™ User gar nicht in Kontakt mit diesem Tool kommt.

### upgrade
Wenig überraschend updatet man sein System mit `rpm-ostree upgrade`. Die Option hat ein paar Schalter, aber der einzig nennenswerte ist `--reboot`, der das System nach Abschluss rebootet.

### cancel
Kann man nutzen, um gerade laufende Operationen abzubrechen.

### rollback
Man macht ein älteres Deployment zum default, in das man als nächstes bootet. Hilfreich, wenn das aktuelle Deployment kaputt ist oder einfach nicht gefällt.

### reset
Mit der Option `reset` kann man das aktuelle Deployment zurücksetzen. Das ist in dem Moment nützlich, wenn man z.B. ein rebase machen möchte, da das in der Regel nur funktioniert, wenn das Image möglichst unmodifiziert ist. Die interessantesten Schalter von `reset` dürften
- `-l` bzw. `--overlays` entfernt alle Overlays, also nachträglich zum Image hinzugefügte Pakete.
- `-o` bzw. `--overrides` entfernt alle Overrides, z.B. werden so desinstallierte Pakete wieder installiert
- `-r` bzw. `--reboot` sollte selbsterklärend sein.

Weitere Optionen gibt es über `rpm-ostree reset --help`.

### apply-live
Immer wen man Veränderungen am Deployment vornimmt ohne rebooten zu wollen, kommt diese Option ins Spiel. Entweder als Schalter wie bei `rpm-ostree install --apply-live $packages` oder als eigene Option wie z.B. `rpm-ostree apply-live`.
In beiden Fällen versucht rpm-ostree die Änderungen direkt anzuwenden, so dass kein Reboot von Nöten ist. Bei einigen Fällen, wie dem installieren von proprietären Treibern, kommt man aber um einen Reboot nicht herum.

