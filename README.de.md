# FLAtlas

![Windows](https://img.shields.io/badge/Windows-Desktop-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Omarchy%20%2F%20Arch-1793D1?style=for-the-badge&logo=linux&logoColor=white)
![Freelancer](https://img.shields.io/badge/Freelancer-Modding-00A3FF?style=for-the-badge)
![2D und 3D](https://img.shields.io/badge/2D%20%2B%203D-Systemeditor-7B61FF?style=for-the-badge)
![Community](https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)

[Read in English](README.md) | [Читать по-русски](README.ru.md)

**FLAtlas** ist ein Desktop-Tool für Windows und Linux für die Freelancer-Modding-Community.

Es hilft dabei, Freelancer-Daten mit praktischen Editoren, 2D/3D-Systemansichten, Modding-Werkzeugen und sichereren Arbeitsabläufen zu prüfen, zu bearbeiten und besser zu verstehen.

![Universum-Editor von FLAtlas (v0.8.5)](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/PREVIEW.png)

## Download

**Aktuelles Release: [FLAtlas v0.13.0 Beta](https://github.com/flathack/FLAtlas-V2/releases/tag/v0.13.0)**

- [Windows-x64-ZIP](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/FLAtlas-V2-v0.13.0-win-x64.zip)
- [SHA-256-Prüfsumme für das Windows-ZIP](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/FLAtlas-V2-v0.13.0-win-x64.zip.sha256)
- [Omarchy-/Arch-Linux-x64-ZIP](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/FLAtlas-V2-v0.13.0-linux-x64.zip)
- [SHA-256-Prüfsumme für das Linux-ZIP](https://github.com/flathack/FLAtlas-V2/releases/download/v0.13.0/FLAtlas-V2-v0.13.0-linux-x64.zip.sha256)

Mit FLAtlas v0.13.0 kannst du Planeten, Ringe und Sternenhimmel erzeugen, sechs Systementwürfe vergleichen und vor dem Platzieren die Routen prüfen. Der Mod-Manager bietet Git-Sicherungspunkte und einen direkten Dateivergleich. Der INI-Editor erklärt Schlüssel beim Tippen.

Neu in v0.12.1: Neue Systeme landen unter Linux im richtigen Ordner, und Texturen entfernter Modelle flimmern dort nicht mehr. Dazu Korrekturen in Auswahlfeldern, 3D-Ansicht, Base Builder und Patrouillenzonen.

Neu in v0.12.0: Die 3D-Systemansicht ist ein vollständiger Systemeditor und zeigt Sternenhimmel, Nebel, Asteroidenfelder und Effekte. Für REM-Mods gibt es einen Planeten-Editor für Gebäude und Gelände, dazu einen Editor für THN-Szenen. Viele Fehler im System- und Basis-Editor sind behoben, und große Systeme öffnen viel schneller.

v0.11.1 behebt, dass `FLAtlas_resources.dll` unter Windows in v0.9.0 bis v0.11.0 auf 4 GB anwachsen konnte. Eine angewachsene Datei schrumpft wieder, sobald der nächste Name oder die nächste Infocard hineingeschrieben wird.

Neu in v0.11.0: ein Editor für ALE-Partikeleffekte und ungespeicherte Änderungen, die sofort in der Live-Ansicht von Freelancer Open Skies erscheinen (ab Open Skies 0.17.0). Eine Prüfung aller Werkzeuge hat Datenverluste, Abstürze und viele kleinere Fehler behoben.


Der einfachste Weg zu FLAtlas ist das aktuelle GitHub-Release.

[![Aktuelles Release herunterladen](https://img.shields.io/badge/Download-Aktuelles%20Release-2EA44F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/flathack/FLAtlas-V2/releases/latest)
[![Auf ModDB ansehen](https://img.shields.io/badge/Ansehen%20auf-ModDB-F28C28?style=for-the-badge)](https://www.moddb.com/games/freelancer/downloads/flatlas-v2-windows-2d3d-system-editor-idseditor-trade-data-npc)
[![Discord beitreten](https://img.shields.io/badge/Discord-Beitreten-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/fY9qweRWGn)

Alle veröffentlichten Versionen, Prüfsummen und Release-Hinweise findest du hier:

[Alle GitHub-Releases](https://github.com/flathack/FLAtlas-V2/releases)

## Was Du Damit Machen Kannst

FLAtlas ist für Modder gebaut, die direkt mit Freelancer-Daten arbeiten wollen, ohne ständig zwischen vielen kleinen Tools zu wechseln.

- Systeme, Basen, Universumsdaten, INI-Dateien, IDS-Einträge, Infocards, Handelsdaten, NPC-Daten und Mod-Ressourcen bearbeiten.
- Interaktive 2D- und 3D-Vorschauen für Systeme, Objekte, Zonen, Basen, Docking Rings, Tradelanes und Verbindungen nutzen.
- Spieldaten prüfen und anpassen, während die Zusammenhänge zwischen Dateien übersichtlich bleiben.
- Hilfswerkzeuge für Patches, Pfadsuche, Screenshots, Updates und das Starten deiner Mod-Umgebung verwenden.

## Enthaltene Werkzeuge

- **Mod Manager** - Freelancer-Installationen, Mods und den aktiven Bearbeitungskontext verwalten.
- **Universe Editor** - Universumsweite Systemdaten und Verbindungen prüfen und bearbeiten.
- **System Editor** - Systemobjekte, Zonen, Basen, Lanes, Felder, Ringe und zugehörige Systemdaten visuell bearbeiten.
- **File Editor** - Freelancer-INI-Dateien direkt in FLAtlas durchsuchen und bearbeiten.
- **Trade Routes** - Warenrouten, Basispreise und Handelsmöglichkeiten analysieren.
- **IDS Editor** - IDS-Namen und Infocards bearbeiten, die von Freelancer-Ressourcen genutzt werden.
- **NPC Editor** - Mbases-NPCs, Bestechungen, Gerüchte, Outfits, Stimmen und zugehörige Basisbevölkerung bearbeiten.
- **Faction Editor** - Fraktionen und Beziehungsdaten bearbeiten.
- **News Editor** - News- und Gerüchttext-Zuweisungen bearbeiten.
- **3D Model Viewer** - Freelancer-Modelle durchsuchen und in der Vorschau ansehen.
- **Equipment Visualizer** - Waffenmodelle, Projektile, Effekte und Feuerwerte untersuchen.
- **Audio Manager** - Freelancer-Audiodateien untersuchen, exportieren, ersetzen und konvertieren.
- **WAV Converter** - PCM-WAV-Dateien stapelweise in ein geprüftes Freelancer-kompatibles Profil konvertieren.
- **BINI Converter** - BINI-codierte INI-Dateien in editierbare Text-INI-Dateien umwandeln.
- **Translator Tool** - IDS-Einträge scannen und ausgewählte Texte nach ausdrücklicher Zustimmung optional übersetzen.
- **Plugin Catalog** - Externe Freelancer-Tools mit Anbieterlinks und Lizenzhinweisen durchsuchen.
- **Field Creator** - Asteroiden- und Nebelfeld-Templates mit platzierten Assets erstellen.

## Erste Schritte

1. Lade die Windows- oder Linux-ZIP von der Release-Seite herunter.
2. Entpacke die ZIP in einen Ordner deiner Wahl.
3. Starte unter Windows `FLAtlas.exe` oder unter Linux `./run-flatlas.sh`.
4. Wähle deine Freelancer-Installation oder Mod-Installation aus.
5. Öffne den gewünschten Editor oder das passende Werkzeug und erkunde deine Daten.

FLAtlas ersetzt keine Freelancer-Installation. Es arbeitet mit einem vorhandenen Spiel- oder Mod-Ordner.

## Systemanforderungen

- **Betriebssystem:** Windows 10 oder neuer oder Omarchy/Arch Linux
- **Architektur:** x64
- **Spieldaten:** Eine vorhandene Freelancer-Installation oder Mod-Installation
- **Runtime:** Die Windows-ZIP enthält Qt 6.8.3 und MinGW; die Linux-ZIP benötigt die Systempakete `qt6-base`, `qt6-3d`, `qt6-multimedia` und `qt6-multimedia-ffmpeg`
- **Backups:** Lege vor größeren Änderungen Backups wichtiger Mod-Dateien an

Windows 7, Windows 8/8.1 und 32-bit Windows werden nicht unterstützt. Für Qt 6.8.3 wird Windows 10 ab Version 1809 empfohlen. Unter Linux benötigst du `wine` zum Starten von Freelancer und Windows-Tools sowie `unzip` für ZIP-Updates. Die Linux-ZIP ist für Omarchy/Arch gebaut und kein eigenständiges Paket für andere Distributionen.

## Hilfe Und Community

Fragen, Bugreports, Ideen, Feedback und Entwicklungsthemen sind auf Discord willkommen:

[![Der FLAtlas-Discord-Community beitreten](https://img.shields.io/badge/FLAtlas-Discord%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/fY9qweRWGn)

Wenn etwas nicht wie erwartet funktioniert, beschreibe bitte, was du bearbeitet hast, worauf du geklickt hast und welchen Freelancer- oder Mod-Ordner du verwendet hast. Das macht Probleme deutlich leichter reproduzierbar.

## Hinweise

Dieses GitHub-Repository ist die öffentliche Download- und Release-Seite für FLAtlas.

Freelancer ist ein Spiel von Digital Anvil und Microsoft. FLAtlas ist ein Community-Modding-Tool und ist nicht mit Microsoft verbunden oder von Microsoft unterstützt.
