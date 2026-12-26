# Tobla - Divine Path VR

**[ToblaVR 0.1.3 für Windows x64 herunterladen](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/download/v0.1.3/ToblaVR-0.1.3.zip)** · [Versionshinweise](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/tag/v0.1.3) · [English](README.md)

Eine kostenlose, inoffizielle OpenXR-Mod für [Tobla - Divine Path auf Steam](https://store.steampowered.com/app/2717750/Tobla_Divine_Path/). Hebe einen Würfel mit der rechten Hand an und schau dich nach dem nächsten Schalter um. Der Würfel bleibt dort, wohin du zeigst. Sobald die Tauschfunktion freigeschaltet ist, kannst du zwei Blöcke nacheinander anvisieren und ihre Plätze tauschen.

| Beide Hände in Stereo-3D | Würfel tragen | Blöcke tauschen |
|:---:|:---:|:---:|
| [![Beide Hände im Innenhof](hands.png)](hands.png) | [![Würfel mit der rechten Hand anheben](carry.png)](carry.png) | [![Den zweiten Block anvisieren](swap.png)](swap.png) |

*Öffentliche Beta · Spielaufnahmen aus den Entwicklungsversionen 0.1.1 und 0.1.2 mit simuliertem Tracking.*

## Installation

Du brauchst das Steam-Spiel, Windows x64, Direct3D 11, eine aktive OpenXR-Laufzeit und zwei Bewegungscontroller. Getestet mit der Quest und Steam-Build `15418311`. Die Mod verwendet deinen normalen Spielstand.

1. Schließe das Spiel. Klicke in Steam mit der rechten Maustaste auf **Tobla - Divine Path → Verwalten → Lokale Dateien durchsuchen**.
2. Entpacke den **gesamten Inhalt von [ToblaVR-0.1.3.zip](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/download/v0.1.3/ToblaVR-0.1.3.zip)** in diesen Ordner. Danach liegt `winhttp.dll` neben `Tobla - Divine Path.exe`. Der Mod-Loader ist enthalten. Vorhandene Mod-Loader bitte nicht überschreiben. Die *Source code*-Archive von GitHub enthalten nur Anleitungen und Bilder.
3. Verbinde Headset und Controller und klicke in Steam auf **Spielen**. Lass die Startoptionen leer. Der erste Start kann etwas länger dauern. Optional kannst du das Spiel in der Windows-Eingabeaufforderung mit `start "" "steam://rungameid/2717750"` über Steam starten.

## Steuerung

Im Hauptmenü mit dem linken Stick wählen und mit **A** bestätigen. Im Level geradeaus schauen und beide Sticks gleichzeitig drücken, um die Sicht zu zentrieren.

| Quest-Eingabe | Aktion |
|---|---|
| Linker Stick / rechter Stick | Gehen / stufenweise oder fließend drehen |
| A / B | Springen oder bestätigen / zurück |
| Rechter Griff oder X | Aufheben, ablegen oder Schalter betätigen |
| Rechter Trigger | Ersten Block wählen, loslassen und zweiten Block wählen |
| Linker Griff, dann Y | Pausieren und VR-Einstellungen öffnen |

Unter **Bild** startet die Renderauflösung bei **100 %** der OpenXR-Empfehlung. Bei Bedarf kannst du sie in 5-Prozent-Schritten senken. Unter **Hände** passt du die Handhaltung unabhängig vom Zielstrahl an. Halte in den Einstellungen **X** für eine Vorschau gedrückt.

**F9** wechselt zum Monitor oder versucht die VR-Verbindung erneut. Zum Entfernen der Mod bei geschlossenem Spiel `BepInEx\plugins\ToblaVR` aus dem Spielordner verschieben. BepInEx bleibt installiert.

[Fehler melden](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/issues) am besten mit Headset, Laufzeit und Level. Ein kompletter Durchlauf und weitere Headsets stehen noch aus.

Danke an King-EJ für das Unity VR Mod Kit und an Astien für die OpenXR-Brücke. Nur zur kostenlosen, nicht kommerziellen Weitergabe mit den beiliegenden Lizenzen.
