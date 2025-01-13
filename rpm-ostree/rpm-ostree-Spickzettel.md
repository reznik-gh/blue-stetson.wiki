Hier mal ein paar nützliche Dinge, die man immer mal wieder gebrauchen kann:

## reset
Mit der Option `reset` kann man das aktuelle Deployment zurücksetzen. Das ist in dem Moment nützlich, wenn man z.B. ein rebase machen möchte, da das in der Regel nur funktioniert, wenn das Image möglichst unmodifiziert ist. Die interessantesten Schalter von `reset` dürften
- `-l` bzw. `--overlays` entfernt alle Overlays, also nachträglich zum Image hinzugefügte Pakete.
- `-o` bzw. `--overrides` entfernt alle Overrides, z.B. werden so desinstallierte Pakete wieder installiert
- `-r` bzw. `--reboot` sollte selbsterklärend sein.

Weitere Optionen gibt es über `rpm-ostree reset --help`.

## apply-live
Immer wen man Veränderungen am Deployment vornimmt ohne rebooten zu wollen, kommt diese Option ins Spiel. Entweder als Schalter wie bei `rpm-ostree install --apply-live $packages` oder als eigene Option wie z.B. `rpm-ostree apply-live`.
In beiden Fällen versucht rpm-ostree die Änderungen direkt anzuwenden, so dass kein Reboot von Nöten ist. Bei einigen Fällen, wie dem installieren von proprietären Treibern, kommt man aber um einen Reboot nicht herum.

