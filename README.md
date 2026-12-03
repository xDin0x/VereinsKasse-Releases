# VereinsKasse – Installationsdateien

Dieses Repository enthält ausschließlich die **Installationsdateien und Update-Informationen** der VereinsKasse
(Windows-Desktop-App für offene Forderungen und Mahnungen im Verein).

- Kein Quellcode, keine Vereins- oder Personendaten.
- Die installierte App prüft beim Start, ob hier eine neuere Version vorliegt, und bietet das Update an.
  Updates sind signiert; die App installiert nur Updates mit gültiger Signatur.
- Fälle, Dokumente, Mitglieder und Einstellungen bleiben bei Updates erhalten – sie liegen im Benutzerordner
  (`%APPDATA%\de.vereinskasse.app`), nicht im Programmordner. Vor jedem Update legt die App eine Sicherung an.

## Installation

Unter [Releases](../../releases/latest) die Datei `VereinsKasse_…_x64-setup.exe` herunterladen und ausführen.
Da die Installationsdatei nicht mit einem kostenpflichtigen Zertifikat signiert ist, zeigt Windows beim ersten
Start ggf. „Der Computer wurde durch Windows geschützt“ – dann „Weitere Informationen“ → „Trotzdem ausführen“.
